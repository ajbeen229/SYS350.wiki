# Github Source Control

In any good scenario, we are using GitHub to upload our code and keep track of it in a professional way. Before we do that, however, we need an IDE to write our code:

     sudo snap install code --classic

This will install Visual Studio Code Classic for us. Now we can clone our git repository. This is a very simple, intuitive task in Visual Studio Code or command line, but first we need git itself:

    sudo apt install git

### Visual Studio

    Source Control > Clone Repository > Sign In to GitHub > Choose Repository

**OR**

### Command Line
```
git clone https://github.com/ajbeen229/SYS350.git (web link to repo)
```
> This will also prompt for a sign in

Now we can check the status of our cloned repository using `git status`!

![image](https://github.com/user-attachments/assets/b09d1b04-0309-43fa-89b5-8fdf8c0d65bb)

# pyVmomi

For this portion of the class we'll be using pyVmomi which uses python to script actions against vCenter. To install:
```
sudo apt update
sudo apt install python3-pip
pip3 install wheel
pip3 install pyvmomi
pip3 install pyvim
```

We can then use pyVim to connect manually (for now) to our vCenter server and get some information:

![image](https://github.com/user-attachments/assets/e2e0e638-8923-419b-a358-22fe4b484ec2)



















