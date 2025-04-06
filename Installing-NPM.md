
NPM comes with **Node.js**, so to install NPM, you first need to install Node.js. Follow the steps below to get started:

---

### **Step 1: Go to the Node.js Website**

1. Open your web browser (like Google Chrome, Firefox, or Safari).
2. Type the following URL in the address bar:
   ```
   https://nodejs.org
   ```
3. Press **Enter** to go to the website.

---

### **Step 2: Download Node.js**

On the Node.js website, you’ll see two download options:

- **LTS (Long Term Support)**: This version is more stable and is recommended for most users.
- **Current**: This version has the latest features but might not be as stable.

For beginners and most users, we recommend downloading the **LTS version**.

1. **Click on the green button labeled "LTS"** to download the stable version.

   It should automatically start downloading the installer suitable for your operating system (Windows, macOS, or Linux).

---

### **Step 3: Install Node.js and NPM**

1. **Locate the Downloaded File**:
   After the download is complete, open the folder where the installer file was saved.

2. **Run the Installer**:
   - On **Windows**: Double-click the `.msi` file to run the installer.
   - On **macOS**: Double-click the `.pkg` file to run the installer.
   - On **Linux**: Follow the specific instructions for your distribution (usually by using the terminal).

3. **Follow the Installation Wizard**:
   - For **Windows/macOS**, just follow the on-screen instructions, and accept the default settings.
   - The installer will automatically install both **Node.js** and **NPM**.

4. **Wait for the Installation to Complete**:
   After a few moments, the installation process will be complete.

---

### **Step 4: Verify the Installation**

Once Node.js and NPM are installed, you can check if everything is working properly by running a few commands in the terminal or command prompt.

1. **Open the Command Prompt (Windows)** or **Terminal (macOS/Linux)**:
   - On **Windows**, search for **Command Prompt** or **PowerShell** in the Start Menu.
   - On **macOS**, open **Terminal** (you can search for it using Spotlight).
   - On **Linux**, open **Terminal** from your applications.

2. **Check Node.js Version**:
   Type the following command and press **Enter**:
   ```bash
   node -v
   ```
   This command will show the version of **Node.js** installed on your computer. It should look something like:
   ```
   v16.14.0
   ```

3. **Check NPM Version**:
   To check the version of **NPM**, type the following command and press **Enter**:
   ```bash
   npm -v
   ```
   You should see a version number like:
   ```
   8.3.0
   ```

If you see version numbers for both Node.js and NPM, congratulations! You've successfully installed **NPM**.

---

### **Step 5: Updating NPM (Optional)**

Sometimes, NPM releases newer versions with important updates or bug fixes. To make sure you have the latest version of NPM, you can update it by running the following command in your terminal or command prompt:

```bash
npm install -g npm
```

This will update NPM to the latest version globally.

---

### **Step 6: Troubleshooting (If Necessary)**

If you ran into any issues during the installation, here are a few troubleshooting tips:

- **Error with the Installer**: If the installer doesn’t run correctly, try downloading it again or using the version from the official Node.js website.
- **Permission Issues**: On macOS or Linux, you might need to add `sudo` before commands like `npm install -g npm` to grant administrative permissions.
- **Missing PATH**: Sometimes, Node.js and NPM might not be added to your system’s PATH automatically. If you encounter this problem, you may need to manually add the path to your system’s environment variables.

---
