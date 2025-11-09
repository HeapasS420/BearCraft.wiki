# Github Desktop (Recommended)
this is the simplest method with Github using which is the most user-friendly of the two options
we also recommend you to complete the tutorial repository after installing before doing anything, as it is a great way to get into understanding how Github functions as a whole.

* [Download](https://desktop.github.com/download/)

for additional help you can always check the [Guide](https://docs.github.com/en/desktop)



# WSL with Git
To contribute to this project you'll need to install and know the basics of [git](https://git-scm.com/), which we went over [here](https://github.com/HeapasS420/BearPack/wiki/What-is-git).
You'll also need to install an Ubuntu environment of WSL (Windows Subsystem for linux) for the best developer experience (if you use windows), I'll briefly share Guides and resources on how to do this.
 
1. ['Install Windows Subsystem for Linux (WSL)'](https://youtu.be/gTf32sX9ci0?si=AgtVep7FYXyuOU3c&t=128) -- by [TechWithCosta](https://www.youtube.com/@TechWithCosta)

2. ['Linux on Windows......Windows on Linux'](https://youtu.be/vxTW22y8zV8?si=L95U8PJ96PvRXC0T) -- by [NetworkChuck](https://www.youtube.com/@NetworkChuck)

If you don't want to, or can't use WSL, you can basically follow this guide in powershell/gitbash, or any prefered development environment, but you will need to use outside resources in certain parts.

**PLEASE READ CAREFULLY**


***


## Setup git and github-cli
Open up WSL with your instance of Ubuntu, and run 
```sh
sudo apt install git
```

and another more complex command.
```sh
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
	&& out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
	&& cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& sudo mkdir -p -m 755 /etc/apt/sources.list.d \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y
```

Now **make sure you already have a github account**, if not you'll need to make one. Then run
```sh
gh auth login
```

and add your email and name to gits config using,
```sh
git config --global user.name "Your Name"

git config --global user.email "youremail@yourdomain.com"
```
it doesn't need to match the one used for your github, but it will be used to identify you in your commits.

***
## building curseforge builds, and adding mods
For adding mods and making re-distribute-able build to the mod pack we use a tool called pakku, 
and luckily it comes with the repo so you don't have to install it, all you need is a java runtime.
```sh
sudo apt install openjdk-17-jdk
```

To build BearPack run
```
java -jar pakku.jar export
```

to add mods or anything else follow the awesome guide on the [pakku wiki](https://juraj-hrivnak.github.io/Pakku/home.html).

## Cloning the repo
to clone the repo
```sh
git clone -b dev https://github.com/HeapasS420/BearPack.git
```
make sure to clone the dev branch, main is for stable releases only.

Then [cd](https://www.man7.org/linux/man-pages/man1/cd.1p.html) into the new directory
```sh
cd BearPack
```

you are now in the repo. but before you make any changes you need to make a feature branch.
```sh
git branch example_feature_branch_name

git checkout example_feature_branch_name
```

## Contributing to the repo
after making a change say editing a file, or adding a new feature you'll need to tell git about these new files.
```sh
git add config/example_mod_config.json
```

You can also use basic bash syntax like globs (*) to add multiple files,

```sh
git add kubejs/server_scripts/examplemod/*.js

git add kubejs/assets/kubejs/textures/item/*dye*
```

or you can tell git to add all the files, git can find (WARNING: can be slow on large projects, and can cause bugs in rare cases).
```sh
git add .
```

Now to commit these changes run
```sh
git commit -m "Title summarizing the changes" -m "longer description, if needed"
```
remember to do this with every file you add, or change. this keeps track of files added, and makes things easy to revert.

Once you feel the new feature you wanted to add is complete, submit the feature branch.
```sh
git push origin example_feature_branch_name
```
Someone will review it, possibly ask you questions, and merge it if everything is all good.