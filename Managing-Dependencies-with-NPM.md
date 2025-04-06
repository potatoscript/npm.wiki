Managing dependencies is a key aspect of modern JavaScript development, and NPM (Node Package Manager) makes this process seamless. In this tutorial, we’ll explore how to use NPM to manage both **runtime** and **development** dependencies in your project, as well as how to update and remove dependencies.


### **Step 1: Understanding Dependencies**

In any Node.js project, you'll typically work with two types of dependencies:

1. **Runtime Dependencies**: These are libraries that your application needs to function (e.g., Express, Lodash).
2. **Development Dependencies**: These are libraries you need for development but not for production (e.g., testing frameworks like Jest, or build tools like Webpack).

---

### **Step 2: Installing Dependencies**

The most common way to install dependencies is by using the `npm install` command.

#### **Installing a Runtime Dependency**

To install a package as a runtime dependency, use:

```bash
npm install <package-name>
```

For example, to install the **Express** package:

```bash
npm install express
```

This command does the following:
- Downloads the specified package from the NPM registry.
- Adds it to the **`dependencies`** section of your `package.json` file.

**After installation**, your `package.json` will include Express under **dependencies**:

```json
{
  "dependencies": {
    "express": "^4.17.1"
  }
}
```

---

#### **Installing a Development Dependency**

To install a package as a development dependency, use:

```bash
npm install <package-name> --save-dev
```

For example, to install **Jest** for testing:

```bash
npm install jest --save-dev
```

This will add Jest to the **`devDependencies`** section of your `package.json`:

```json
{
  "devDependencies": {
    "jest": "^26.0.0"
  }
}
```

---

### **Step 3: Installing All Dependencies**

When you clone a project or receive an existing project, you’ll need to install all dependencies listed in the `package.json` file.

To do this, simply run:

```bash
npm install
```

This will install both **runtime** and **development** dependencies, ensuring that the project is set up and ready to go.

---

### **Step 4: Checking Installed Packages**

You can check which packages are installed in your project by running:

```bash
npm list
```

This will display a tree of all installed packages and their versions.

**Example Output**:
```bash
my-project@1.0.0 /path/to/project
├── express@4.17.1
└── jest@26.0.0
```

You can also use the `--depth` flag to limit the tree depth, for example:

```bash
npm list --depth=0
```

This will only show the top-level dependencies (directly installed packages).

---

### **Step 5: Updating Dependencies**

As your project evolves, you’ll need to keep your dependencies up to date. NPM allows you to do this with a simple command.

#### **Updating All Dependencies**

To update all dependencies in your project to the latest version within the specified version range, run:

```bash
npm update
```

This will update the packages listed in the `dependencies` and `devDependencies` sections of your `package.json`.

#### **Updating a Specific Package**

To update a specific package, run:

```bash
npm update <package-name>
```

For example, to update **Express** to the latest version compatible with your specified version range:

```bash
npm update express
```

---

### **Step 6: Removing Dependencies**

Over time, you may no longer need certain packages in your project. NPM makes it easy to remove unused dependencies.

#### **Removing a Runtime Dependency**

To remove a runtime dependency, run:

```bash
npm uninstall <package-name>
```

For example, to remove **Express**:

```bash
npm uninstall express
```

This will:
- Remove **Express** from your `node_modules` folder.
- Remove the corresponding entry from the **`dependencies`** section of your `package.json` file.

#### **Removing a Development Dependency**

To remove a development dependency, use the `--save-dev` flag:

```bash
npm uninstall <package-name> --save-dev
```

For example, to remove **Jest**:

```bash
npm uninstall jest --save-dev
```

---

### **Step 7: Viewing and Managing Package Versions**

Managing the versions of your packages is critical to ensuring compatibility and stability. NPM uses **semantic versioning** to manage package versions, which consists of **major**, **minor**, and **patch** versions.

#### **Understanding Versioning**

In the `package.json` file, you will typically see version numbers with prefixes:

- `^`: This allows automatic updates for **minor** and **patch** versions.
- `~`: This allows automatic updates for **patch** versions only.
- No prefix: This locks the version to the exact one specified.

**Example**:

```json
"express": "^4.17.1"
```

The `^4.17.1` version allows updates to any **minor** or **patch** version of Express, such as `4.18.0` or `4.17.2`.

#### **Checking for Outdated Packages**

To check which packages are outdated, run:

```bash
npm outdated
```

This command will show you:
- The current installed version.
- The wanted version (according to your `package.json`).
- The latest version available.

---

### **Step 8: Managing Global Dependencies**

In addition to project-specific dependencies, you might need to install global dependencies for your development environment.

To install a package globally, use:

```bash
npm install -g <package-name>
```

For example, to install **TypeScript** globally:

```bash
npm install -g typescript
```

To check for globally installed packages:

```bash
npm list -g --depth=0
```

---

### **Step 9: Using `package-lock.json`**

The **`package-lock.json`** file is automatically generated when you install dependencies. It locks the exact version of dependencies, ensuring that the same versions are installed across different environments.

- **Why is `package-lock.json` important?**
  - It ensures reproducibility: all developers on the project get the same versions.
  - It helps with security and stability by locking down the versions of packages.

---
