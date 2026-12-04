# Ethereum Blockchain Graph Demo

## Summary
This demo shows how to query the [AWS Public Blockchain Dataset](https://registry.opendata.aws/aws-public-blockchain/) as a graph using PuppyGraph. Starting from a [known phishing wallet](https://etherscan.io/address/0xbe356f13b7b1bc6d89abcbd6272b40427231411f) flagged by HashDit, we trace ETH gas-funding infrastructure and USDT flows through a coordinated collection network to its final destinations. Zero ETL required.

AWS Public Blockchain Data was accessed on 2026-05-20 from https://registry.opendata.aws/aws-public-blockchain.

> **Disclaimer:** This demo is provided as an example for learning and evaluation only. It is not production-ready; review, test, and adapt it to your own requirements before using it in a production environment. You use it at your own risk.

## Prerequisites
- Docker
- AWS CLI
- An AWS account with permissions for S3 and Glue

## Data Preparation

### 1. Configure AWS credentials
```bash
aws configure --profile demo
export AWS_PROFILE=demo
```

Copy `.env.example` to `.env` and fill in your AWS credentials and region:
```bash
cp .env.example .env
```

Use the same AWS keys in `.env` as in your demo profile (aws configure export-credentials --profile demo --format env-no-export prints them)

> [!WARNING]
> `PUPPYGRAPH_PASSWORD` defaults to `puppygraph123`, PuppyGraph's publicly known default. Change it to a strong password of your own, and never commit `.env` to version control.

### 2. Install dependencies
```bash
uv venv .venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

### 3. Create a private S3 bucket for Parquet data

The following are configured in `.env`:

- `TARGET_BUCKET`: bucket for S3 data and Iceberg metadata. Bucket names are global across all AWS accounts, so replace `YOUR_ACCOUNT_ID` with your account ID.
- `TARGET_DB`: Glue database name
- `AWS_REGION`: AWS region for the bucket and Glue
- `DATE_START` / `DATE_END`: date range of blockchain data to fetch

Load them into your shell and create the bucket:
```bash
export $(grep -E '^(TARGET_BUCKET|TARGET_DB|AWS_REGION|DATE_START|DATE_END)=' .env)
aws s3 mb s3://$TARGET_BUCKET --profile demo
```

Then fetch the data:
```bash
uv run get_data.py --profile demo
```

### 4. Run the connectivity check
Verifies your credentials, bucket access, and Glue reachability before running anything that writes metadata.
```bash
uv run check_aws_connectivity.py --profile demo
```

### 5. Register the Iceberg table
Spin up the official Spark container and run `setup.py` via `spark-submit`. This creates an empty Iceberg table in Glue and registers all Parquet files currently present under `s3://$TARGET_BUCKET/eth/<table>/` — no data is moved. If your bucket already contains multiple date partitions, make sure it only includes the partitions you want to register before running this step.
```bash
docker run -it \
  --name spark-container \
  -p 4040:4040 \
  -v .:/spark-container \
  -w /spark-container \
  --env-file .env \
  --user root \
  apache/spark:3.5.1 \
  /bin/bash
```

Inside the container:
```bash
export PATH=$PATH:/opt/spark/bin

spark-submit \
  --packages "org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.9.2,org.apache.iceberg:iceberg-aws-bundle:1.9.2,org.apache.hadoop:hadoop-aws:3.3.4" \
  --conf "spark.jars.ivy=/spark-container/ivy" \
  setup.py --create --add-files
```

The setup script supports the following flags:

- `--create` — Creates the Iceberg tables in Glue if they don't already exist.
- `--add-files` — Registers all Parquet files under `s3://$TARGET_BUCKET/eth/` as Iceberg metadata. No data is moved.
- `--create --add-files` — Run together for a fresh setup.

Type `exit` when done, then clean up the container:
```bash
docker stop spark-container
docker rm spark-container
```

## PuppyGraph Deployment
Start PuppyGraph using Docker by running the following command:
```bash
docker run \
  -p 8081:8081 -p 8182:8182 -p 7687:7687 \
  --env-file .env \
  -d --name puppy --rm --pull=always \
  puppygraph/puppygraph:latest
```

> [!NOTE]
> This demo uses the latest publicly available PuppyGraph image. We recommend always pulling the latest PuppyGraph image to get the most recent security fixes.

## Modeling the Graph
1. Log into the PuppyGraph Web UI at http://localhost:8081 with the following credentials:
   - Username: `puppygraph`
   - Password: the `PUPPYGRAPH_PASSWORD` set in `.env` (default `puppygraph123`)

2. Upload the schema `schema.json`:
   - Click **Upload Schema**, select `schema.json` and click **Upload**.
   - You can also use `curl` to upload the schema from the terminal. The first line loads `PUPPYGRAPH_PASSWORD` from `.env` into your shell:
     ```bash
     export $(grep '^PUPPYGRAPH_PASSWORD=' .env)
     curl -XPOST -H "content-type: application/json" \
       --data-binary @./schema.json \
       --user "puppygraph:$PUPPYGRAPH_PASSWORD" \
       localhost:8081/schema
     ```

> [!NOTE]
> When uploading the schema, wait until the Cluster panel shows the cluster is up. Uploading too early fails with `replicationNum 1 exceeds the number of available compute nodes (0)`.

## Querying the Graph

Navigate to the Query panel on the left side. The Graph Query tab offers an interactive environment for querying the graph using Gremlin and Cypher. After each query, remember to clear the graph panel before executing the next query. You can do this by clicking the **Clear Canvas** button in the top-right corner.

Example Queries:

1. Who is the controller funding, and at what scale?
```cypher
MATCH path = (controller:Address)-[:TRANSACTS_TO*2..3]->(wallet:Address)
WHERE id(controller) = 'Address[0xbe356f13b7b1bc6d89abcbd6272b40427231411f]'
RETURN path, id(wallet)
LIMIT 100
```
![](/use-case-demos/web3-eth-aws-demo/images/1.png)

2. Which wallets are feeding the collection address?
```cypher
MATCH path = (src:Address)-[:TRANSFERS_TOKEN_TO*1..3]->(x:Address)
WHERE id(x) = 'Address[0x00000000000000000000000006fd7938a3bfe3be6eee4c8626048d7489f793b0]'
  AND ALL(e IN relationships(path)
      WHERE e.token_address = '0xdac17f958d2ee523a2206206994597c13d831ec7')
RETURN path
LIMIT 300
```
![](/use-case-demos/web3-eth-aws-demo/images/2.png)

3. Where does the USDT flow after leaving the collection point?
```cypher
MATCH path = (x:Address)-[:TRANSFERS_TOKEN_TO*1..3]->(dst:Address)
WHERE id(x) = 'Address[0x00000000000000000000000006fd7938a3bfe3be6eee4c8626048d7489f793b0]'
  AND ALL(e IN relationships(path)
      WHERE e.token_address = '0xdac17f958d2ee523a2206206994597c13d831ec7')
RETURN path
LIMIT 300
```
![](/use-case-demos/web3-eth-aws-demo/images/3.png)

## Cleanup and Teardown
To stop and remove the PuppyGraph container, run:
```bash
docker stop puppy
```

To remove the Iceberg data and Glue database created for this demo, run:
```bash
export $(grep -E '^(TARGET_BUCKET|TARGET_DB|AWS_REGION)=' .env)
aws s3 rm s3://$TARGET_BUCKET/iceberg/ --recursive --profile demo
aws s3 rm s3://$TARGET_BUCKET/eth/ --recursive --profile demo
aws glue delete-database --name $TARGET_DB --profile demo
```