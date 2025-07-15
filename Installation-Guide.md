## 🚀 Setting Up Your Virtual Machine with the Installation Script

This guide will walk you through setting up your development environment on the virtual machine (VM) using the provided `installation.sh` script. This script will automatically download and configure all the necessary dependencies for the project.

-----

### 1\. Connect to Your VM

First, you'll need to establish a secure connection to your assigned VM.

  * Open your terminal or command prompt.

  * Use the `ssh` command to log in with your RCS ID. Replace `your_rcs_id` with your actual RCS ID.

    ```bash
    ssh your_rcs_id@nanotoon.cs.rpi.edu
    ```

  * You will be prompted to enter your **RCS ID password** to complete the login.

-----

### 2\. Create the Installation Script File

Once you're logged into the VM, you'll create the script file.

  * If this is your first time setting up the VM, create an empty file named `installation.sh` using the `touch` command. This command creates a new, blank file in your current directory.

    ```bash
    touch installation.sh
    ```

  * Next, open this new file using the `vim` text editor.

    ```bash
    vim installation.sh
    ```

-----

### 3\. Add the Script Content

Now it's time to add the installation commands to your file.

  * In your web browser, navigate to the `installation.sh` file within the NanoSpace GitHub repository.
  * **Copy** the entire contents of the file.
  * Return to your terminal where `vim` is running. Press the `i` key to enter **Insert Mode**, then paste the copied script content into the editor.
  * Once pasted, press the `Esc` key to exit Insert Mode, then type `:wq` and press `Enter` to **save and quit** `vim`.

-----

### 4\. Execute the Installation Script

With the script in place, you can now run it to set up your environment.

  * Execute the script using the `bash` command. You'll need to use `sudo` to grant the script the necessary administrative permissions to install software.

    ```bash
    sudo bash installation.sh /var/www/nanospace
    ```

  * You will be prompted to enter your RCS password again to authorize the `sudo` command.

  * The script will now begin downloading and installing all the project dependencies. Please be patient, as this process may take several minutes. ⏳

Once the script finishes, your VM will be fully configured and ready for development. Great job\! 👍