# Resources

- [DigitalOcean Tutorial: How to Set Up a New TypeScript Project](https://www.digitalocean.com/community/tutorials/typescript-new-project)

# Setting Up TypeScript

## Initialisation

```bash
# In the project directory
npm install typescript --save-dev
npx tsc --init

# Update .gitignore
node_modules
```

## Compilation

```bash
# Setup compilation output in tsconfig.json
"rootDir": "./src",
"outDir": "./build"

# Add outDir to .gitignore
build/**

# Compile with
npx tsc
```