NPM scripts are a powerful feature of the Node Package Manager (NPM) that allow you to automate common tasks, such as building, testing, and running your project. By defining custom scripts in your `package.json` file, you can easily execute repetitive tasks with a simple command.


### **Step 1: Understanding NPM Scripts**

In the `package.json` file, under the `"scripts"` field, you can define various scripts that can be executed through the NPM command line interface. These scripts are commonly used to automate tasks such as:

- Running tests
- Building the project
- Starting a server
- Deploying the application

---

### **Step 2: Basic Script Structure**

Here’s the basic structure for defining scripts in the `package.json` file:

```json
{
  "scripts": {
    "script-name": "command-to-execute"
  }
}
```

For example:

```json
{
  "scripts": {
    "start": "node app.js",
    "test": "jest"
  }
}
```

This means you can run `npm start` to execute `node app.js` and `npm test` to run `jest`.

---

### **Step 3: Commonly Used NPM Scripts**

#### **1. `start` Script**

This is one of the most common scripts. It’s usually used to start a server or launch the application.

```json
{
  "scripts": {
    "start": "node server.js"
  }
}
```

Run the script with:

```bash
npm start
```

If `start` is not defined in the `scripts` field, `npm start` will try to run `node server.js` by default.

---

#### **2. `test` Script**

This script is used to run tests. By default, NPM will look for a test script, and if you haven’t defined one, it will run the test suite configured (e.g., Jest, Mocha).

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

To run the tests:

```bash
npm test
```

---

#### **3. `build` Script**

The `build` script is used to build the project for production. For example, if you're using Webpack, Babel, or another build tool, this script might run those tools.

```json
{
  "scripts": {
    "build": "webpack --config webpack.prod.js"
  }
}
```

To run the build process:

```bash
npm run build
```

---

#### **4. `dev` Script**

This is commonly used for development purposes, often with tools like Webpack in development mode or for running a local server.

```json
{
  "scripts": {
    "dev": "webpack-dev-server --mode development"
  }
}
```

To run the development server:

```bash
npm run dev
```

---

#### **5. `lint` Script**

You can automate code linting with a `lint` script. For example, if you're using ESLint, you can define it as follows:

```json
{
  "scripts": {
    "lint": "eslint ."
  }
}
```

To run linting:

```bash
npm run lint
```

---

#### **6. `pre` and `post` Scripts**

NPM supports **lifecycle** scripts, such as `pre` and `post`. These scripts allow you to execute tasks before or after another script. For example, you can define a `pretest` script that runs before `test`.

```json
{
  "scripts": {
    "pretest": "npm run lint",
    "test": "jest"
  }
}
```

In this example, `npm run lint` will run first when you execute `npm test`.

You can also define a `post` script:

```json
{
  "scripts": {
    "postbuild": "echo 'Build complete!'"
  }
}
```

---

### **Step 4: Advanced NPM Scripts**

#### **1. Running Multiple Commands in One Script**

You can run multiple commands in a single script by separating them with `&&` (for sequential execution) or `&` (for parallel execution). For example:

```json
{
  "scripts": {
    "build-and-test": "npm run build && npm test"
  }
}
```

This script will first run `npm run build` and, if it succeeds, it will run `npm test`.

---

#### **2. Using Node Modules in Scripts**

You can directly execute Node.js modules in your NPM scripts without having to reference their full paths. This is especially useful when using tools like Babel or Jest.

For example:

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

In this case, `npm run test` will run Jest without you needing to manually specify its path.

---

#### **3. Using Environment Variables in Scripts**

You can also define environment variables directly within your NPM scripts. For example:

```json
{
  "scripts": {
    "start": "NODE_ENV=production node server.js"
  }
}
```

This sets `NODE_ENV` to `production` before running the server.

Note that on Windows, you may need a different syntax to set environment variables:

```json
{
  "scripts": {
    "start": "set NODE_ENV=production && node server.js"
  }
}
```

---

### **Step 5: NPM Script Commands Summary**

Here’s a comprehensive list of commonly used scripts:

| **Script**  | **Purpose**                                  | **Command**                |
|-------------|----------------------------------------------|----------------------------|
| `start`     | Starts the application/server.               | `npm start`                |
| `test`      | Runs unit tests.                             | `npm test`                 |
| `build`     | Builds the project for production.           | `npm run build`            |
| `dev`       | Runs the application in development mode.    | `npm run dev`              |
| `lint`      | Lints the project files.                     | `npm run lint`             |
| `pre<name>` | Executes before a script (e.g., `pretest`).   | `npm run pretest`          |
| `post<name>`| Executes after a script (e.g., `postbuild`). | `npm run postbuild`        |
| `build-and-test` | Runs build followed by tests.            | `npm run build-and-test`   |

---

### **Step 6: Running NPM Scripts in Parallel**

To run multiple scripts in parallel (i.e., simultaneously), you can use a tool like **`npm-run-all`**:

1. Install the package:

   ```bash
   npm install npm-run-all --save-dev
   ```

2. Define parallel scripts:

   ```json
   {
     "scripts": {
       "dev": "npm-run-all --parallel watch lint",
       "watch": "webpack --watch",
       "lint": "eslint ."
     }
   }
   ```

Now, `npm run dev` will run both the `watch` and `lint` scripts in parallel.

---

### **Step 7: Conclusion**

NPM scripts provide a highly customizable way to automate common tasks in your development workflow. By using scripts such as `start`, `test`, `build`, `dev`, and others, you can simplify many complex tasks and make your development process more efficient.

The key points to remember:
- Scripts are defined in the `"scripts"` section of `package.json`.
- You can run multiple commands using `&&` or `npm-run-all` for parallel execution.
- Lifecycle scripts like `pre` and `post` help you hook into other scripts for better task management.
