# Azure Terraform Lab: Load Balancer

This project provisions an Azure Standard Load Balancer.

## Resources Created

1.  **Public IP**: Static, Standard SKU.
2.  **Load Balancer**: Standard SKU with Frontend configuration.
3.  **Backend Pool**: Empty pool (ready to accept NICs).
4.  **Health Probe**: Checks port 80.
5.  **LB Rule**: Routes traffic from Frontend:80 to Backend:80.

## Usage

1.  **Login**:
    ```bash
    az login
    ```

2.  **Initialize**:
    ```bash
    terraform init
    ```

3.  **Plan**:
    ```bash
    terraform plan
    ```

4.  **Apply**:
    ```bash
    terraform apply
    ```
