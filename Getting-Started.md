# Installation & Setup

## Prerequisites
Before getting started, ensure you have the following installed and ready to go:

- **Node.js** (version 14.x or higher)
  - Download from [Node.js official website](https://nodejs.org/en/).
- **Yarn** (version 1.x or higher)
  - Install Yarn following the [official documentation](https://classic.yarnpkg.com/en/docs/install).
- **Basic knowledge of TypeScript**
  - Familiarity with TypeScript syntax and best practices is recommended.


## Steps

### 1. Use This Repository as a Template

1. **Navigate to the Template Repository**  
   Go to the GitHub page for this repository.

2. **Click "Use this template"**  
   On the repository’s main page, you’ll see a green button that says “Use this template.”  
   Click it and select **Create a new repository**.

3. **Name Your New Repository**  
   Give your new repository a descriptive name (e.g., `my-custom-qoreapp`) and decide if it will be **Public** or **Private**.

4. **Create Repository from Template**  
   Once you confirm, GitHub will generate a new repository using this template.

### 2. Clone Your New Repository

After your new repository is created, clone it locally:

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
```
```bash
cd  <your-repo-name>
```

### 3. Install Dependencies

Inside the project folder, install the required dependencies:

```bash
yarn install
```

### 4. Build

Perform your first build of the example app to make sure everything works fine

```
yarn build
```

After building - check that your `/dist` folder contains a single `index.js` file.

## Next Steps
* [[Qore Custom App]]
* [[Actions]]
* [[Triggers]]
* [[Publishing]]