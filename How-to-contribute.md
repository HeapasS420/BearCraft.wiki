To contribute to this project you'll need to install and know the basics of [git](https://git-scm.com/), which we went over [here](https://github.com/HeapasS420/BearPack/wiki/What-is-git).
You'll also need to install an Ubuntu environment of WSL (Windows Subsystem for linux) for the best developer experience (if you use windows), I'll briefly share Guides and resources on how to do this.

1. ['Install Windows Subsystem for Linux (WSL)'](https://youtu.be/gTf32sX9ci0?si=AgtVep7FYXyuOU3c&t=128) -- by [TechWithCosta](https://www.youtube.com/@TechWithCosta)

2. ['Linux on Windows......Windows on Linux'](https://youtu.be/vxTW22y8zV8?si=L95U8PJ96PvRXC0T) -- by [NetworkChuck](https://www.youtube.com/@NetworkChuck)


***


## Setup git and github-cli
open up the windows terminal with your instance of Ubuntu, and run 
```sh
sudo apt install git
```

and another more complex command 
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

now **make sure you already have a github account**, if not you'll need to make one. then run
```sh
gh auth login
```

and add your email and name to gits config using 
```sh
git config --global user.name "Your Name"
```

```sh
git config --global user.email "youremail@yourdomain.com"
```
it doesn't need to match the one used for your github, but it will be used to identify you in your commits.

***

## Cloning the repo
to clone the repo
```sh
git clone https://github.com/HeapasS420/BearPack.git
```

then [cd](https://www.man7.org/linux/man-pages/man1/cd.1p.html) into the new directory
```sh
cd BearPack
```
you are now in the repo