<p align="center">
  Google Cloud Platform — Metadata-Managed SSH Keys (Project-Level)
</p>

---

# Step-01: Introduction

In Google Cloud, you can manage SSH access to your virtual machines (VMs) in several ways.  
Understanding these options is essential for the **GACE (Google Associate Cloud Engineer)** exam and for securing production environments.

---

### SSH Connection Management Methods

| **Method** | **Description** |
|-------------|-----------------|
| **Metadata-managed SSH (Project/Instance Level)** | SSH keys are stored in project or instance metadata. By default, temporary keys are created automatically when connecting via the Console or `gcloud`. |
| **Manually Managed SSH Keys** | You manually generate SSH keys on your local machine and upload the **public key** to project metadata. |
| **Instance-level SSH Keys** | Keys applied only to a single VM. They override any project-level SSH keys. |
| **OS Login (Recommended)** | Google-managed IAM-based SSH method that maps IAM users to Linux accounts for more secure and auditable access. |

---

### Focus of This Section
In this exercise, we will focus on **Metadata-Managed SSH at the Project Level** —  
specifically, how to **manually generate and upload custom SSH keys** to control VM access.

---

# Step-02: Create SSH Keys Manually (Public and Private Key)

Manual SSH key management allows you to control user access independently, but it also comes with operational risks.

---

### Risks of Manual Key Management

- Keys can become **orphaned** (no longer used but still valid).  
- Harder to track **who has access** across multiple VMs.  
- Keys must be **rotated manually**, increasing administrative effort.  
- Potential exposure if private keys are shared or stored insecurely.

---

# Step-02: Practical Example: Viewing the gcloud SSH Command

In the Google Cloud Console, when you click the **SSH** button next to your VM instance,  
you’ll notice a small arrow (🔽) next to it.

1. Click the arrow, then select **View gcloud command**.  
2. Google Cloud will display the exact command it uses behind the scenes, for example:

   ```
   gcloud compute ssh vm1 \
     --zone=us-central1-a \
     --project=ania-levelup
   ```
  This is the same SSH process that you can run manually — either in Cloud Shell
  or in your local terminal using the Google Cloud SDK.

---

## Step-03: Prepare a Working Directory for SSH Keys

We are now moving into the practical part of the exercise.  
This example uses **Cloud Shell**, but you can also perform the same steps on your **local machine** if you have the Google Cloud SDK installed.

---

### Purpose

Before generating SSH keys, it’s a good practice to create a **dedicated folder** to store them.  
This helps you:
- Keep your SSH files organized  
- Avoid overwriting other SSH keys stored in your default `~/.ssh` directory  
- Maintain a clear separation between project-specific and personal keys  
- Simplify cleanup or rotation later

---

### Commands

1. **Create a working directory for SSH keys:**
   ```
   mkdir -p ~/ssh-keys
   ```

2. Navigate into the directory:

   ```
    cd ~/ssh-keys
   ```

These commands:

- Create a new folder called `ssh-keys` inside your home directory (if it doesn’t already exist)
- Set it as your current working directory for all subsequent SSH key operations

After completing this step, you are ready to generate and manage SSH keys specifically for your GCP project **`ania-levelup`**.

---

## Step-04: Generate SSH Keys Using the RSA Algorithm

In this step, we will generate a new SSH key pair using the **RSA** algorithm.

---

### Why RSA?

**RSA** is one of the oldest and most widely used **asymmetric cryptographic algorithms**.  
It is commonly used for generating **SSH keys** that allow secure authentication and encryption between your local environment and Google Cloud VMs.

In simple terms:
- RSA uses **two separate keys** — a **public key** and a **private key**.
- The **public key** is shared with Google Cloud (uploaded to metadata).
- The **private key** remains with you and must be **kept secret**.
- Together, they ensure **secure, encrypted, and verified access** to your VM instances.

---

Next, we will generate the RSA key pair for our project **`ania-levelup`** in the following step.

---

## Step-05: Generate an RSA SSH Key Pair

Now that you are in your working directory (`~/ssh-keys`), it’s time to generate your **RSA SSH key pair**.  
This key pair will allow you to securely connect to your VM instances in the project **`ania-levelup`**.

---

### Command

Run the following command:

```
ssh-keygen -t rsa -f ssh-keys-custom -C ania1
```

### Explanation

- **`-t rsa`** — specifies the **RSA algorithm**, which is an asymmetric encryption method used to generate secure key pairs.
- **`-f ssh-keys-custom`** — defines the **file name prefix** for your SSH key pair:
  - **Private key:** `ssh-keys-custom`
  - **Public key:** `ssh-keys-custom.pub`
- **`-C ania1`** — adds a **comment or label** (typically your username or identifier) to help you recognize the key later.

### Passphrase Prompt

During the SSH key generation process, you’ll see the following prompts:
- Enter passphrase (empty for no passphrase):
- Enter same passphrase again:

For this **demo**, simply press **ENTER** twice to skip setting a passphrase.  
This means the private key will not require a password when used.

> **Note:** In **production environments**, it is strongly recommended to set a **secure passphrase** to protect your private key from unauthorized use.

---

## Step-06: Secure and Review Your SSH Keys

After generating your RSA key pair, the next step is to **secure your private key** and **review your public key**.

---

### Secure the Private Key

Set restrictive permissions on your private key file:

```
chmod 400 ssh-keys-custom
```

### Why `400`?

The permission mode **`400`** means:

- **Read-only** for the file owner  
- **No write or execute permissions** for anyone else  

SSH will **refuse to use a key** if it’s too open (for example, permissions like `644` or `600` may still trigger warnings).

This ensures that only the **file owner** can read the private key — no other users or processes have access.

> **In short:** Owner can read. No one else can do anything.


### Display the Public Key

To view (and later copy) the contents of your **public SSH key**, run the following command:

```
cat ssh-keys-custom.pub
```
This command displays your public key, which you will upload to Google Cloud Project Metadata in the next step.

### After Completing This Step

- Your **private key** is now properly secured.  
- Your **public key** is ready to be added to your project **`ania-levelup`** for SSH authentication.

---

## Step-07: Add the Public SSH Key to Project Metadata

Now it’s time to upload your **public SSH key** to your Google Cloud project.  
This allows Google Compute Engine to recognize and authorize your connection when you use your private key.

---

### Why This Step Is Important

Google Cloud uses **metadata** to manage SSH access to VM instances.  
By adding your **public key** to the **project-level metadata**, you are effectively granting SSH access to **all VMs** in the project — unless an instance overrides these settings with its own metadata.

This approach is convenient for administrators who want consistent access across multiple machines.

---

### Procedure

1. In the **Google Cloud Console**, navigate to:  
   **Compute Engine → Settings → Metadata → SSH Keys**

2. Click **Edit**, then select **Add Item**.

3. Open your local key directory and **copy the contents** of your public key file:
   ```
   cat ssh-keys-custom.pub
   ```
4. Paste the contents of the file into the text box in the Console.
5. Click Save, wait a few seconds, and then refresh the page.

### What You Should See

After refreshing the page, you should see a new **SSH key entry** in the list.  
The **comment field** (for example, `ania1`) will match the one you provided during key generation.

This confirms that your **public key has been successfully uploaded** to project metadata.

---

### Summary

- Your **public key** is now stored in **project-level metadata** for the project **`ania-levelup`**.  
- Any **VM instance** in this project will now accept SSH connections from your corresponding **private key**.  
- This method enables **centralized SSH key management** for all VM instances within the same project.

---

## Step-08: Connect to the VM Using a Standard SSH Client

Now that your **public key** is uploaded to project metadata, you can connect to your VM using any standard SSH client — from your local terminal or another secure environment.

---

### Requirements

Before connecting, make sure you have the following:

- **Private key file:** `ssh-keys-custom`  
- **Username:** the same one used during key generation (e.g., `ania1`)  
- **External IP address** of your VM instance (found in the Google Cloud Console under **Compute Engine → VM Instances → External IP**)

---

### Commands

1. **Navigate to your SSH key directory:**
   ```
   cd ~/ssh-keys
   ```
2. Connect to your VM using the private key:
   ```
   ssh -i ssh-keys-custom <username>@<External_IP>
   ```

### First Connection: Host Verification and Access Confirmation

During your first SSH connection attempt, you’ll see a message similar to this:
 ```
The authenticity of host 'XX.XX.XX.XX' can't be established.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
Type: yes
 ```

If everything is configured correctly, you’ll successfully connect to your VM and see a terminal prompt similar to: ania1@vm1:~$

This confirms that:

- Your **private key** authenticated successfully  
- Your **public key** was recognized from **project metadata**  
- You now have **shell access** to the VM instance in project **`ania-levelup`**

### Verify Your Connection

Once connected to your VM, run the following commands to confirm your user identity and the machine name:

```
id
hostname
```

### Explanation

- **`id`** — displays information about your current Linux user (for example, `uid=1001(ania1)`), confirming that you are logged in as the correct account.  
- **`hostname`** — shows the name of the VM instance you are connected to (for example, `vm1`).  

If both commands return the expected results, it confirms that your SSH connection to the VM in project **`ania-levelup`** is fully functional.
