# What this repo is
### .gitignore  
The `.gitignore` file specifies intentionally untracked files that Git should ignore.  
Files and directories listed in this file will not be included in version control,  
helping to avoid committing sensitive information, temporary files, or build artifacts.  

### Repository Purpose  
This repository is designed for [insert purpose here, e.g., "managing a web application project" or "hosting a Python library"].  
It contains all the necessary source code, configuration files, and documentation  
required to develop, test, and deploy the project.  

# Setup  
### Step 1: Initialize a new Node.js project  
```bash  
npm init -y  
```  
This command creates a `package.json` file, which is used to manage the project's dependencies and metadata.  

### Step 2: Install development dependencies  
```bash  
npm i -D tsc typescript ts-node nodemon  
```  
- `typescript`: Adds TypeScript support to the project.  
- `tsc`: The TypeScript compiler, used to compile `.ts` files into `.js`.  
- `ts-node`: Allows running TypeScript files directly without pre-compiling them.  
- `nodemon`: Automatically restarts the application when file changes are detected, useful for development.  

### Step 3: Initialize a TypeScript configuration file 

Note: You'll need typescript installed globally in order to use `tsc`.

```bash
npm i -g typescript
```

---

This command generates a `tsconfig.json` file, which is used to configure TypeScript options for the project.  

```bash  
tsc --init  
```  



### Step 4: Create an entry file  
Create a file named `index.ts` in the root of your project. Add the following code to it:  
```typescript  
const message: string = "Hello, TypeScript!";  
console.log(message);  
```  

### Step 5: Add scripts to `package.json`  
Add the following scripts to the `package.json` file:  
```json  
"scripts": {  
  "dev": "ts-node ./index.ts",  
  "dev:watch": "nodemon --exec \"ts-node ./index.ts\""  
}  
```  
- `dev`: Runs the `index.ts` file using `ts-node`.  
- `dev:watch` (optional): Runs the `index.ts` file with `nodemon`, restarting automatically on file changes.  
