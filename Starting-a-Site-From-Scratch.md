Create a repository on GitHub (if it's not already created) and follow the steps below.  

We'll use `example.dev` as our example project.  You'll change it to be what your project name is.

1) Make our local webroot

```
cd ~/web/
mkdir example.dev
cd example.dev
```

2) Clone the starter into the right directory

```
git clone git@github.com:TMBR/starter.git html
cd html
```

3) Change the theme name to match the project

**make sure to change "example" to a project-friendly name. All lower-case and hyphenated.**
```
cd wp-content/themes
mv tmbr example
```

4) Remove our .git folder from /html/ and make our new repository locally

```
cd ../..
rm -rf .git
git init
```

5) Configure our new local repository and push it up to origin
```
git remote add origin git@github.com:TMBR/example.git
git add --all .
git commit -m "initial add of new repository based off starter theme"
```

6) Go into theme and install our packages and libraries
```
cd wp-content/themes/example
bower install
npm install
```

7) Add and configure the various libraries.