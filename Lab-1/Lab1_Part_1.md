# HELM-ArgoCD-Lab1-Part-1

## In this lab we will create a NodeJS application and deploy it to the Openshift cluster

### Part 1 let's build our application

#### 1. Create a new folder named Application (this will be our root application folder) in this folder create another folder named "src"

```Bash
mkdir Application
cd Application
mkdir src
```

#### 2. Create a new file called app.js

```Bash
cd src
touch app.js
npm init
```

Fill in the fields:

- package-name = hello-world
- version = 1.0.0
- description = application for workshop
- entrypoint = app.js
- all the rest leave empty

#### 3. Open the file in VScode(codespaces) and create a basic web application

```js
const express = require('express');
const app = express();
const router = express.Router();
var port = process.env.PORT || 8080;

router.get('/', function (req, res) {
  res.send(`Hello World!`);
});

app.use('/', router);
app.listen(port);

console.log(`Running at Port ${port}`);
```

#### 4. Test the application locally to see if it works

```Bash
npm install express router
node app.js
```

The codespaces environment will notify you with a link to the Application access or you can:

```Bash
curl http://localhost:8080
```

Add a .gitignore to the root folder to not sync the Node Modules folder.

```Bash
cd ..
touch .gitignore
echo "src/node_modules" >> .gitignore
```

Commit and push the new file to the Repo

```Bash
git add .
git commit -m "hello-world app"
git push
```

#### 5. Now let's build a Container for our app and push it to our quay.io image registry

i. Create a Dockerfile in our Home folder

```Bash
touch Dockerfile
```

ii. Open the Dockerfile with VScode and create the following Dockerfile

```Dockerfile
FROM registry.access.redhat.com/ubi8/nodejs-16

# Create app directory
WORKDIR /tmp

USER root

# Copy package.json to the workdir
COPY src/package*.json ./

# Install npm dependencies
RUN npm install && npm audit fix --force

# Copy the application file to the working directory
COPY src .

# Create local env variable for the PORT
ENV PORT 8080

USER 1001

EXPOSE 8080
CMD [ "node", "app.js" ]
```

iii. Build the container image

```Bash
docker build . -t quay.io/<quay-userName>/<imageName>:v1
```

> **Note:** Don't forget to remove the `<` and `>` characters after replacing them with your actual quay username and image name!

And wait for it to finish

Navigate to <www.quay.io>, and login with your quay username and password

- Click on "+ Create New Repository".
- Enter the image name you enter in the docker build step.
- Select public
- Select (Empty repository)
- Click "Create Public Repository"

iiii. Push the image to the quay.io registry

```Bash
$ docker login -u <userName> -p <Password> quay.io

'Login Successful'

$ docker push quay.io/<userName>/<imageName>:v1
...

pushed successfully!
```

Add, commit, and push our changes to the Git

```Bash
git add .
git commit -m "added Dockerfile"
git push
```

## Great Job You have Finished Part 1

### Now you can start part 2