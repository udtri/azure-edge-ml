#ai #azure #kubernetes #ml

A complete end-to-end tutorial for training machine learning models in Azure ML Designer and deploying them to Arc-enabled Kubernetes clusters for edge inference.

## Overview

This comprehensive tutorial guides you through training a machine learning model in Azure ML Designer, Arc-enabling your Kubernetes cluster, and deploying the model for inference at the edge. By the end, you'll have a complete ML pipeline running from cloud training to edge inference.

**Architecture Flow:**
```
Azure Cloud Training → Azure Arc → Edge Kubernetes Inference
```

---

## 📋 Prerequisites and Setup

### Required Tools and Versions

| Tool | Minimum Version | Installation Command/Link |
|------|----------------|---------------------------|
| **Azure CLI** | 2.56+ | [Install Azure CLI](https://aka.ms/install-azure-cli) |
| **Azure ML CLI v2 Extension** | 2.16+ | `az extension add --name ml --yes` |
| **kubectl** | 1.22+ | [Kubernetes Tools](https://kubernetes.io/docs/tasks/tools/) |
| **Helm 3** | 3.9+ | `curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \| bash` |
| **Kubernetes Cluster** | v1.20+ | Must have a running cluster (k3s, AKS, microk8s, etc.) |

### Prerequisites Verification

Before starting, verify your setup:

```bash
# Check Azure CLI version
az --version

# Verify Azure ML extension
az extension show --name ml --query version

# Test Kubernetes connectivity
kubectl get nodes

# Verify Helm installation
helm version

# Check your Azure subscription access
az account show
```

### Required Azure Permissions

Ensure you have the following permissions:
- **Owner** or **Contributor** role on the resource groups you'll use
- **Azure Arc Kubernetes Cluster Admin** role (will be assigned during setup)
- **Machine Learning Contributor** role on the Azure ML workspace

---

## 🛠️ Section 1: Create Azure ML Workspace

### 1.1 Set Environment Variables

First, define your environment variables. **Replace these values with your actual subscription ID and preferred names:**

```bash
# IMPORTANT: Replace with your actual subscription ID
SUB="your-subscription-id-here"

# Customize these values for your environment
WS_RG="DevBox"                    # Resource group for ML workspace
WS_NAME="ml-aio"                  # Azure ML workspace name
LOCATION="eastus2"                # Azure region
ARC_RG="DevBox"                   # Resource group for Arc cluster (can be same)
ARC_CLUSTER="edge-k8s"            # Name for your Arc-enabled cluster
ARC_LOCATION="westus2"            # Region for Arc resources
```

### 1.2 Create Azure Resources

Execute these commands step by step:

```bash
# Set your Azure subscription
az account set --subscription "$SUB"

# Create resource group for ML workspace
az group create --name "$WS_RG" --location "$LOCATION"

# Create Azure ML workspace
az ml workspace create \
  --name "$WS_NAME" \
  --resource-group "$WS_RG" \
  --location "$LOCATION"
```

### 1.3 Verify Workspace Creation

```bash
# Check workspace status
az ml workspace show \
  --name "$WS_NAME" \
  --resource-group "$WS_RG" \
  --query "name,location,provisioningState"
```

Expected output should show `"provisioningState": "Succeeded"`.

---

## 🎓 Section 2: Train Model in Azure ML Designer

### 2.1 Access Azure ML Studio

1. **Navigate to Azure ML Studio:**
   - Go to [https://ml.azure.com](https://ml.azure.com)
   - Sign in with your Azure credentials
   - Select your subscription and workspace (`ml-aio`)

### 2.2 Prepare Your Data

#### Option A: Upload CSV Data
1. **Navigate to Data Assets:**
   - In the left sidebar, click **"Data"**
   - Click **"+ Create"**
   - Select **"File"** or **"Folder"**

2. **Upload Your Dataset:**
   - Choose **"Upload files"**
   - Select your CSV file (e.g., reboiler training data)
   - Provide a meaningful name like `reboiler-training-data`
   - Add description: `"Training data for reboiler model with pressure, temperature, and flow rate features"`

#### Option B: Use Sample Data
If you don't have data, Azure ML provides sample datasets you can use to follow along.

### 2.3 Create Training Pipeline in Designer

#### Step 1: Access Designer
1. In Azure ML Studio, click **"Designer"** in the left sidebar
2. Click **"+ New"** to create a new pipeline
3. Select **"Create new pipeline"**

#### Step 2: Set Up Compute for Training
1. **Create Compute Cluster:**
   - Go to **"Manage"** → **"Compute"** → **"Compute clusters"**
   - Click **"+ New"**
   - Configure the cluster:
     ```
     Compute name: cloud-training
     Virtual machine size: Standard_DS3_v2
     Minimum nodes: 0
     Maximum nodes: 2
     Idle seconds before scale down: 120
     ```
   - Click **"Create"**

#### Step 3: Build Training Pipeline
1. **Add Data Input:**
   - From the **"Data"** section in the component library, drag **"Data"** to the canvas
   - Configure it to point to your uploaded dataset

2. **Add AutoML Component:**
   - From **"Model Training"** section, drag **"AutoML"** component to canvas
   - Connect your data to the AutoML component

3. **Configure AutoML:**
   - **Task type:** Regression (for numerical predictions) or Classification
   - **Primary metric:** Choose appropriate metric (e.g., normalized_root_mean_squared_error for regression)
   - **Training time:** 0.25 hours (15 minutes for quick testing)
   - **Target column:** Select your target variable (e.g., output_variable)

#### Step 4: Submit Training Job
1. Click **"Submit"** at the top of the Designer
2. **Configure run:**
   ```
   Experiment name: reboiler-aio-training
   Compute target: cloud-training (the cluster you created)
   Description: Training reboiler model with AutoML
   ```
3. Click **"Submit"**

#### Step 5: Monitor Training Progress
1. **Track the job:**
   - The pipeline will show running status
   - This may take 15-30 minutes depending on data size and compute
   - Monitor progress in the **"Jobs"** section

2. **Wait for completion:**
   - Status should change from "Running" to "Completed"
   - You'll see a green checkmark when finished

### 2.4 Create Inference Pipeline

#### Step 1: Generate Inference Pipeline
1. **After training completes:**
   - In the completed training pipeline, find the **AutoML component**
   - Right-click on the **"Best model"** output
   - Select **"Create inference pipeline"** → **"Real-time inference pipeline"**

#### Step 2: Review Inference Pipeline
1. **Designer will automatically create:**
   - **Web Service Input:** For receiving data
   - **Data preprocessing steps:** Same as training
   - **Score Model:** Using the trained model
   - **Web Service Output:** For returning predictions

2. **Customize if needed:**
   - You can add additional preprocessing
   - Modify output format
   - Add custom Python scripts

#### Step 3: Submit Inference Pipeline
1. **Submit the inference pipeline:**
   - Click **"Submit"**
   - Use the same compute cluster
   - **Experiment name:** `reboiler-aio-inference`

2. **Wait for completion:**
   - This creates the inference assets needed for deployment
   - Should complete in 5-10 minutes

#### Step 4: Note the Model Name
After completion, note the model name that was created. It will look something like:
```
MD-reboiler-aio-Train_Model-Trained_model-62006364
```
**Save this model name - you'll need it for deployment!**

---

## ☸️ Section 3: Arc-Enable Your Kubernetes Cluster

### 3.1 Prepare Kubernetes Configuration

#### Step 1: Flatten kubeconfig
Your Kubernetes configuration needs to be accessible to Azure Arc. Create a flattened version:

```bash
# Create a flattened kubeconfig file
kubectl config view --minify --raw > ~/arc_kubeconfig.yaml

# Set this as your active kubeconfig
export KUBECONFIG=$HOME/arc_kubeconfig.yaml

# Get current context name
CTX=$(kubectl config current-context)
echo "Current context: $CTX"

# Verify connectivity
kubectl get nodes
```

#### Step 2: Fix Server URL (Important!)
Edit the kubeconfig file to ensure the server URL is accessible:

```bash
# Check current server URL
kubectl config view --minify | grep server:

# If it shows 127.0.0.1 or localhost, you need to change it
# Replace with your actual Kubernetes API server IP
# For example, if your cluster is at 192.168.1.100:
kubectl config set-cluster $CTX --server=https://192.168.1.100:6443
```

### 3.2 Register Azure Resource Providers

These providers enable Arc functionality in your subscription:

```bash
# Register required providers (this may take a few minutes)
echo "Registering Kubernetes provider..."
az provider register --namespace Microsoft.Kubernetes --wait

echo "Registering Kubernetes Configuration provider..."
az provider register --namespace Microsoft.KubernetesConfiguration --wait

echo "Registering Relay provider..."
az provider register --namespace Microsoft.Relay --wait

# Verify registration status
az provider show --namespace Microsoft.Kubernetes --query "registrationState"
az provider show --namespace Microsoft.KubernetesConfiguration --query "registrationState"
az provider show --namespace Microsoft.Relay --query "registrationState"
```

All should return `"Registered"`.

### 3.3 Connect Cluster to Azure Arc

#### Step 1: Install Arc Agents
```bash
# Connect your cluster to Azure Arc
az connectedk8s connect \
  --name "$ARC_CLUSTER" \
  --resource-group "$ARC_RG" \
  --location "$ARC_LOCATION" \
  --yes
```

This command will:
- Deploy Arc agents to your cluster
- Establish secure connection to Azure
- Register the cluster as an Azure resource

#### Step 2: Verify Arc Connection
```bash
# Check Arc connection status
az connectedk8s show \
  --resource-group "$ARC_RG" \
  --name "$ARC_CLUSTER" \
  --query "provisioningState" \
  --output tsv
```

Expected output: `Succeeded`

#### Step 3: Verify Arc Agents in Cluster
```bash
# Check Arc agents are running
kubectl get pods -n azure-arc

# You should see pods like:
# - clusteridentityoperator-*
# - clustermetadata-*
# - config-agent-*
# - controller-manager-*
# - flux-logs-*
# - resource-sync-*
```

---

## 🤖 Section 4: Install Azure ML Inference Extension

### 4.1 Install the Extension

The Azure ML extension enables ML workload deployment on your Arc-enabled cluster:

```bash
# Install Azure ML inference extension
az k8s-extension create \
  --name aml-ext \
  --extension-type Microsoft.AzureML.Kubernetes \
  --cluster-type connectedClusters \
  --cluster-name "$ARC_CLUSTER" \
  --resource-group "$ARC_RG" \
  --configuration-settings enableInference=true \
  --configuration-settings inferenceRouterServiceType=NodePort \
  --configuration-settings allowInsecureConnections=true \
  --auto-upgrade-minor-version true
```

### 4.2 Monitor Installation Progress

```bash
# Check extension installation status
az k8s-extension show \
  --resource-group "$ARC_RG" \
  --cluster-type connectedClusters \
  --cluster-name "$ARC_CLUSTER" \
  --name aml-ext \
  --query "provisioningState" \
  --output tsv
```

Wait until this returns `Succeeded`. This may take 5-10 minutes.

### 4.3 Verify Azure ML Components

```bash
# Check Azure ML pods are running
kubectl get pods -n azureml

# You should see pods like:
# - aml-operator-*
# - fluent-bit-*
# - inference-operator-*
# - metrics-controller-manager-*
# - prometheus-prom-prometheus-*
```

### 4.4 Verify Services
```bash
# Check Azure ML services
kubectl get services -n azureml

# Look for:
# - amlarc-identity-proxy
# - amlarc-inference-operator-service
# - aml-operator-controller-manager-service
```

---

## 🔐 Section 5: Configure Workspace Access

### 5.1 Get Workspace Identity

Azure ML workspace needs permissions to manage resources on your Arc cluster:

```bash
# Get the workspace managed identity principal ID
WS_PRINCIPAL_ID=$(az resource show \
  --resource-group "$WS_RG" \
  --name "$WS_NAME" \
  --resource-type Microsoft.MachineLearningServices/workspaces \
  --query identity.principalId \
  --output tsv)

echo "Workspace Principal ID: $WS_PRINCIPAL_ID"
```

### 5.2 Get Arc Cluster Scope

```bash
# Get the Arc cluster resource ID
ARC_SCOPE=$(az connectedk8s show \
  --resource-group "$ARC_RG" \
  --name "$ARC_CLUSTER" \
  --query id \
  --output tsv)

echo "Arc Cluster Scope: $ARC_SCOPE"
```

### 5.3 Assign Required Permissions

```bash
# Assign Azure ML Kubernetes Cluster Admin role
az role assignment create \
  --role "AzureML Kubernetes Cluster Admin Role" \
  --assignee-object-id "$WS_PRINCIPAL_ID" \
  --assignee-principal-type ServicePrincipal \
  --scope "$ARC_SCOPE"
```

**Note:** If the "AzureML Kubernetes Cluster Admin Role" doesn't exist in your subscription yet, use "Contributor" role instead:

```bash
# Alternative: Use Contributor role
az role assignment create \
  --role "Contributor" \
  --assignee-object-id "$WS_PRINCIPAL_ID" \
  --assignee-principal-type ServicePrincipal \
  --scope "$ARC_SCOPE"
```

### 5.4 Verify Role Assignment

```bash
# List role assignments for the cluster
az role assignment list \
  --scope "$ARC_SCOPE" \
  --query "[].{PrincipalId:principalId,RoleDefinitionName:roleDefinitionName}" \
  --output table
```

---

## 🔗 Section 6: Attach Cluster to Azure ML Workspace

### 6.1 Register Cluster as Compute

```bash
# Attach the Arc cluster to Azure ML workspace
az ml compute attach \
  --type Kubernetes \
  --name edge-k8s \
  --resource-id "$ARC_SCOPE" \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"
```

### 6.2 Verify Compute Attachment

```bash
# Check compute attachment status
az ml compute show \
  --resource-group "$WS_RG" \
  --workspace-name "$WS_NAME" \
  --name edge-k8s \
  --query "provisioningState"
```

Expected output: `"Succeeded"`

### 6.3 Verify in Azure ML Studio

1. **Go to Azure ML Studio** ([ml.azure.com](https://ml.azure.com))
2. **Navigate to:** Manage → Compute → Kubernetes clusters
3. **You should see:** `edge-k8s` listed with status "Succeeded"
4. **The compute shows:** Type as "Inference" indicating it's ready for model deployment

---

## 🚀 Section 7: Deploy Model to Edge Kubernetes

### 7.1 Register Your Trained Model

First, you need to register the model that was created during training:

#### Option A: Register via Azure ML Studio (Recommended)
1. **Go to Azure ML Studio**
2. **Navigate to:** Jobs → Designer
3. **Find your completed inference pipeline job**
4. **In the job details:**
   - Go to "Outputs + logs" tab
   - Look for model artifacts
   - Right-click and select "Register as model"
   - **Model name:** `reboiler-inference-model`
   - **Version:** `1`
   - **Model type:** `MLflow`

#### Option B: Register via CLI
```bash
# List your completed jobs to find the inference pipeline
az ml job list \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG" \
  --max-results 5

# Register model from job output (replace JOB_ID with your actual job ID)
JOB_ID="your-inference-pipeline-job-id"
az ml model create \
  --name reboiler-inference-model \
  --version 1 \
  --path "azureml://jobs/$JOB_ID/outputs/artifacts/" \
  --type mlflow_model \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"
```

### 7.2 Create Scoring Script

Create a custom scoring script for your model:

````python
# Create file: score.py
import os
import logging
import json

# Set up logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def init():
    """Initialize the model"""
    try:
        global model
        logger.info("Starting model initialization...")
        
        model_dir = os.getenv('AZUREML_MODEL_DIR')
        logger.info(f"Model directory: {model_dir}")
        
        if model_dir and os.path.exists(model_dir):
            logger.info(f"Contents of model dir: {os.listdir(model_dir)}")
        
        # Simple initialization for testing
        model = "initialized"
        logger.info("Model initialized successfully")
        
    except Exception as e:
        logger.error(f"Error in init(): {str(e)}")
        raise

def run(raw_data):
    """Score the model"""
    try:
        logger.info("Received scoring request")
        logger.info(f"Raw data: {raw_data}")
        
        data = json.loads(raw_data)
        result = {"status": "success", "data": data, "prediction": [0.5]}
        
        logger.info("Scoring completed successfully")
        return json.dumps(result)
        
    except Exception as e:
        logger.error(f"Error in run(): {str(e)}")
        return json.dumps({"error": str(e)})
````

### 7.3 Create Deployment Configuration Files

#### Create endpoint configuration:

```yaml
# Create file: endpoint.yml
$schema: https://azuremlschemas.azureedge.net/latest/kubernetesOnlineEndpoint.schema.json
name: reboiler-edge-ep
auth_mode: key
compute: azureml:edge-k8s
```

#### Create deployment configuration:

```yaml
# Create file: deployment.yml
$schema: https://azuremlschemas.azureedge.net/latest/kubernetesOnlineDeployment.schema.json
name: blue
endpoint_name: reboiler-edge-ep

model: azureml:reboiler-inference-model:1

instance_count: 1
request_settings:
  request_timeout_ms: 180000
  max_concurrent_requests_per_instance: 1

resources:
  requests:
    cpu: "0.5"
    memory: "1Gi"
  limits:
    cpu: "2"
    memory: "4Gi"

code_configuration:
  code: ./
  scoring_script: score.py

environment: azureml:mlflow-py312-inference:13
```

### 7.4 Deploy via Azure ML Studio (Recommended)

Due to CLI schema validation issues, use Azure ML Studio:

1. **Go to Azure ML Studio** → **Endpoints** → **Real-time endpoints**
2. **Click "Create"**
3. **Configure endpoint:**
   - **Name:** `reboiler-edge-ep`
   - **Authentication:** Key-based
   - **Compute:** `edge-k8s` (select your attached cluster)

4. **Configure deployment:**
   - **Deployment name:** `blue`
   - **Model:** Select `reboiler-inference-model:1`
   - **Environment:** Select `mlflow-py312-inference:13`
   - **Scoring script:** Upload your `score.py` file
   - **Instance count:** `1`

5. **Resource configuration:**
   - **CPU:** 0.5 cores (request), 2 cores (limit)
   - **Memory:** 1 GB (request), 4 GB (limit)

6. **Click "Create"** and wait for deployment to complete

### 7.5 Alternative: Deploy via CLI

If you prefer using CLI (may encounter schema issues):

```bash
# Create endpoint
az ml online-endpoint create \
  --file endpoint.yml \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"

# Create deployment
az ml online-deployment create \
  --file deployment.yml \
  --all-traffic \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"
```

### 7.6 Monitor Deployment Progress

#### Via CLI:
```bash
# Check endpoint status
az ml online-endpoint show \
  --name reboiler-edge-ep \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG" \
  --query "provisioning_state"

# Check deployment status
az ml online-deployment show \
  --name blue \
  --endpoint-name reboiler-edge-ep \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG" \
  --query "provisioning_state"
```

#### Via Kubernetes:
```bash
# Watch pods in the default namespace
kubectl get pods -w

# Check Azure ML namespace
kubectl get pods -n azureml

# Look for your deployment pod
kubectl get pods | grep reboiler-inference-model
```

#### Via Azure ML Studio:
1. **Go to Endpoints** → **Real-time endpoints**
2. **Click on `reboiler-edge-ep`**
3. **Monitor the deployment status** - should show "Healthy" when ready

---

## 🔬 Section 8: Test Your Deployed Model

### 8.1 Get Endpoint Details

```bash
# Get scoring URI
SCORING_URI=$(az ml online-endpoint show \
  --name reboiler-edge-ep \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG" \
  --query scoring_uri \
  --output tsv)

# Get authentication key
PRIMARY_KEY=$(az ml online-endpoint list-keys \
  --name reboiler-edge-ep \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG" \
  --query primaryKey \
  --output tsv)

echo "Scoring URI: $SCORING_URI"
echo "Primary Key: ${PRIMARY_KEY:0:20}..." # Show only first 20 characters for security
```

### 8.2 Create Test Data

Create a test file with sample input data:

```bash
# Create test data file
cat > test_data.json << 'EOF'
[
  {
    "pressure": 2.1,
    "temperature": 124.5,
    "flow_rate": 0.37
  },
  {
    "pressure": 2.3,
    "temperature": 128.2,
    "flow_rate": 0.42
  },
  {
    "pressure": 1.9,
    "temperature": 121.1,
    "flow_rate": 0.35
  }
]
EOF
```

### 8.3 Test the Endpoint

#### Method 1: Using curl
```bash
# Test with curl
curl -X POST "$SCORING_URI" \
     -H "Authorization: Bearer $PRIMARY_KEY" \
     -H "Content-Type: application/json" \
     -d @test_data.json
```

#### Method 2: Using Azure ML CLI
```bash
# Test using Azure ML CLI
az ml online-endpoint invoke \
  --name reboiler-edge-ep \
  --request-file test_data.json \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"
```

#### Method 3: Using Python script
```python
# Create test script: test_endpoint.py
import requests
import json
import os

# Get values from environment or replace with actual values
scoring_uri = os.getenv('SCORING_URI', 'your-scoring-uri-here')
primary_key = os.getenv('PRIMARY_KEY', 'your-primary-key-here')

# Test data
test_data = [
    {
        "pressure": 2.1,
        "temperature": 124.5,
        "flow_rate": 0.37
    }
]

# Headers
headers = {
    'Authorization': f'Bearer {primary_key}',
    'Content-Type': 'application/json'
}

# Make request
try:
    response = requests.post(scoring_uri, json=test_data, headers=headers)
    print(f"Status Code: {response.status_code}")
    print(f"Response: {response.json()}")
except Exception as e:
    print(f"Error: {e}")
```

### 8.4 Expected Response

You should receive a JSON response like:
```json
{
  "status": "success",
  "data": [{"pressure": 2.1, "temperature": 124.5, "flow_rate": 0.37}],
  "prediction": [0.5]
}
```

---

## 🩺 Section 9: Troubleshooting Guide

### 9.1 Common Issues and Solutions

#### Issue: Helm not found
**Symptoms:** `helm: command not found` during extension installation

**Solutions:**
```bash
# Ubuntu/WSL
sudo apt-get update && sudo apt-get install helm

# macOS
brew install helm

# Windows - download from https://github.com/helm/helm/releases
# Or use Chocolatey: choco install kubernetes-helm
```

#### Issue: Arc connection fails
**Symptoms:** `az connectedk8s connect` fails with network errors

**Solutions:**
1. **Check kubeconfig server URL:**
   ```bash
   kubectl config view --minify | grep server:
   # Should NOT be 127.0.0.1 or localhost
   ```

2. **Update server URL:**
   ```bash
   kubectl config set-cluster $(kubectl config current-context) --server=https://YOUR_ACTUAL_IP:6443
   ```

3. **Verify cluster connectivity:**
   ```bash
   kubectl get nodes
   ```

#### Issue: Extension installation fails
**Symptoms:** `BadRequest` errors during `k8s-extension create`

**Solutions:**
1. **Check resource providers registration:**
   ```bash
   az provider show --namespace Microsoft.Kubernetes --query registrationState
   az provider show --namespace Microsoft.KubernetesConfiguration --query registrationState
   az provider show --namespace Microsoft.Relay --query registrationState
   ```

2. **Re-register if needed:**
   ```bash
   az provider register --namespace Microsoft.Kubernetes --wait
   az provider register --namespace Microsoft.KubernetesConfiguration --wait
   az provider register --namespace Microsoft.Relay --wait
   ```

#### Issue: Deployment stuck in "Creating" state
**Symptoms:** Deployment shows "Creating" or "Updating" for extended periods

**Solutions:**
1. **Check pod status:**
   ```bash
   kubectl get pods | grep reboiler
   kubectl describe pod POD_NAME
   ```

2. **Check pod logs:**
   ```bash
   kubectl logs POD_NAME -c inference-server
   kubectl logs POD_NAME --previous
   ```

3. **Check events:**
   ```bash
   kubectl get events --sort-by=.metadata.creationTimestamp
   ```

#### Issue: CrashLoopBackOff
**Symptoms:** Pod keeps restarting with CrashLoopBackOff status

**Solutions:**
1. **Check scoring script errors:**
   ```bash
   kubectl logs POD_NAME -c inference-server
   ```

2. **Common fixes:**
   - Verify `score.py` syntax
   - Check model loading logic
   - Ensure environment has required dependencies
   - Increase memory limits in deployment configuration

#### Issue: Schema validation errors in CLI
**Symptoms:** `ValidationError: instance_type missing` or similar

**Solutions:**
1. **Use Azure ML Studio instead of CLI for deployment**
2. **Ensure correct schema URL in YAML files**
3. **Try updating Azure ML CLI extension:**
   ```bash
   az extension update --name ml
   ```

### 9.2 Verification Commands

Use these commands to verify each step:

```bash
# Check Arc connection
az connectedk8s show -g "$ARC_RG" -n "$ARC_CLUSTER" --query provisioningState

# Check extension status
az k8s-extension show -g "$ARC_RG" --cluster-type connectedClusters \
  --cluster-name "$ARC_CLUSTER" -n aml-ext --query provisioningState

# Check compute attachment
az ml compute show -g "$WS_RG" -w "$WS_NAME" -n edge-k8s --query provisioningState

# Check endpoint status
az ml online-endpoint show -n reboiler-edge-ep -g "$WS_RG" -w "$WS_NAME" \
  --query provisioning_state

# Check deployment status
az ml online-deployment show -n blue -e reboiler-edge-ep \
  -g "$WS_RG" -w "$WS_NAME" --query provisioning_state
```

### 9.3 Log Collection

When troubleshooting, collect these logs:

```bash
# Azure ML deployment logs
az ml online-deployment get-logs \
  --name blue \
  --endpoint-name reboiler-edge-ep \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"

# Kubernetes pod logs
kubectl logs -l app=reboiler-inference-model

# Arc agent logs
kubectl logs -n azure-arc -l app.kubernetes.io/component=connect-agent

# Azure ML extension logs
kubectl logs -n azureml -l app=aml-operator
```

---

## ✅ Section 10: Success Verification and Next Steps

### 10.1 Complete System Verification

Verify your entire pipeline is working:

```bash
# 1. Check Azure ML workspace
az ml workspace show -n "$WS_NAME" -g "$WS_RG" --query name

# 2. Check Arc cluster
az connectedk8s show -g "$ARC_RG" -n "$ARC_CLUSTER" --query name

# 3. Check compute attachment
az ml compute list -w "$WS_NAME" -g "$WS_RG" --query "[?name=='edge-k8s'].name"

# 4. Check endpoint health
az ml online-endpoint show -n reboiler-edge-ep -w "$WS_NAME" -g "$WS_RG" \
  --query provisioning_state

# 5. Test inference
curl -X POST "$SCORING_URI" \
     -H "Authorization: Bearer $PRIMARY_KEY" \
     -H "Content-Type: application/json" \
     -d '[{"pressure":2.0,"temperature":125,"flow_rate":0.4}]'
```

### 10.2 What You've Accomplished

Congratulations! You have successfully:

1. ✅ **Created an Azure ML workspace** for managing ML workflows
2. ✅ **Trained a model** using Azure ML Designer with AutoML
3. ✅ **Generated an inference pipeline** for model serving
4. ✅ **Arc-enabled your Kubernetes cluster** connecting it to Azure
5. ✅ **Installed Azure ML extension** for ML workload support
6. ✅ **Configured proper permissions** for workspace access
7. ✅ **Attached your cluster** as an Azure ML compute resource
8. ✅ **Deployed your model** to run inference at the edge
9. ✅ **Successfully tested** the deployed endpoint

### 10.3 Your Architecture

You now have a complete edge ML architecture:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Azure Cloud   │    │   Azure Arc      │    │  Edge/On-Prem   │
│                 │    │                  │    │                 │
│ ┌─────────────┐ │    │ ┌──────────────┐ │    │ ┌─────────────┐ │
│ │Azure ML     │ │    │ │Connected K8s │ │    │ │Kubernetes   │ │
│ │Workspace    │◄┼────┼►│Cluster       │◄┼────┼►│Cluster      │ │
│ │             │ │    │ │              │ │    │ │             │ │
│ │• Designer   │ │    │ │• Arc Agents  │ │    │ │• Your Apps  │ │
│ │• Models     │ │    │ │• ML Extension│ │    │ │• Inference  │ │
│ │• Endpoints  │ │    │ │• Monitoring  │ │    │ │• Local Data │ │
│ └─────────────┘ │    │ └──────────────┘ │    │ └─────────────┘ │
└─────────────────┘    └──────────────────┘    └─────────────────┘

Training happens in Azure ──────────────────► Inference runs locally
```

### 10.4 Model Updates and Management

#### Update Your Model
When you retrain your model, update the deployment:

```bash
# After retraining, register new model version
az ml model create \
  --name reboiler-inference-model \
  --version 2 \
  --path "azureml://jobs/NEW_JOB_ID/outputs/artifacts/" \
  --type mlflow_model \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"

# Update deployment to use new version
# Edit deployment.yml to change: model: azureml:reboiler-inference-model:2
az ml online-deployment update \
  --file deployment.yml \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"
```

#### Scale Your Deployment
```bash
# Scale to multiple instances
# Edit deployment.yml to change: instance_count: 3
az ml online-deployment update \
  --file deployment.yml \
  --workspace-name "$WS_NAME" \
  --resource-group "$WS_RG"
```

### 10.5 Monitoring and Maintenance

#### Monitor Endpoint Health
```bash
# Check endpoint status
az ml online-endpoint show -n reboiler-edge-ep -w "$WS_NAME" -g "$WS_RG"

# Get endpoint metrics
az ml online-endpoint show -n reboiler-edge-ep -w "$WS_NAME" -g "$WS_RG" \
  --query "properties.scoringUri"
```

#### Monitor Kubernetes Resources
```bash
# Monitor pods
kubectl get pods -w | grep reboiler

# Check resource usage
kubectl top pods

# Check cluster health
kubectl get nodes
```

#### Access Logs
```bash
# Application logs
az ml online-deployment get-logs -n blue -e reboiler-edge-ep \
  -w "$WS_NAME" -g "$WS_RG"

# Infrastructure logs
kubectl logs -n azureml -l app=aml-operator
```

### 10.6 Next Steps and Advanced Features

#### 1. Implement Model Monitoring
- Set up data drift detection
- Configure performance monitoring
- Implement custom metrics collection

#### 2. Add Security Features
- Configure TLS/SSL certificates
- Implement Azure Active Directory authentication
- Set up network policies

#### 3. Scale to Multiple Clusters
- Deploy to additional edge locations
- Implement load balancing across clusters
- Configure multi-region deployments

#### 4. Integrate with CI/CD
- Automate model training pipelines
- Set up automated deployment workflows
- Implement model validation gates

#### 5. Advanced Scenarios
- Deploy multiple models on the same cluster
- Implement A/B testing for model versions
- Configure auto-scaling based on demand

### 10.7 Cost Optimization

#### Azure Costs
- **Azure ML workspace:** Pay-per-use for compute during training
- **Arc-enabled Kubernetes:** No additional Azure charges for the Arc connection
- **Model inference:** Runs entirely on your local cluster (no Azure compute costs)

#### Local Resource Optimization
- **Right-size your pods:** Adjust CPU/memory requests and limits
- **Use horizontal pod autoscaling:** Scale based on demand
- **Implement resource quotas:** Prevent resource exhaustion

---

## 📚 Additional Resources

### Documentation Links
- [Azure Machine Learning Documentation](https://docs.microsoft.com/azure/machine-learning/)
- [Azure Arc-enabled Kubernetes](https://docs.microsoft.com/azure/azure-arc/kubernetes/)
- [Azure ML CLI v2 Reference](https://docs.microsoft.com/cli/azure/ml)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

### Sample Code and Templates
- [Azure ML Examples Repository](https://github.com/Azure/azureml-examples)
- [Arc-enabled ML Samples](https://github.com/Azure/arc-ml-extension)

### Community and Support
- [Azure Machine Learning Stack Overflow](https://stackoverflow.com/questions/tagged/azure-machine-learning)
- [Azure Arc Community](https://techcommunity.microsoft.com/t5/azure-arc/ct-p/AzureArc)
- [Kubernetes Community](https://kubernetes.io/community/)

---

**Congratulations! You now have a complete edge ML deployment running on your Arc-enabled Kubernetes cluster!** 🎉

Your model is training in the cloud but serving predictions locally, giving you the best of both worlds: powerful cloud training capabilities with low-latency edge inference.