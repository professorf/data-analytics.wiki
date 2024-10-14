# Steps for Setting up Miniconda and Python

Unlike R, where you install the language first, followed by the RStudio integrated development environment, in Python we will install a package manager called Miniconda. We will then install the integrated development environment, Visual Studio Code. Finally, we will create a virtual environment and install a specific version of Python within that environment.

## Part 1: The MiniConda package manager

A *package* is a collection of code that is usually written by someone else and shared with the development community, and it performs a useful function such as data storage, analysis, or visualization. A *package manager* makes a package accessible to your code and manages any updates made by the package developer.

Package managers for Python include Pip and Conda. Conda is more flexible and allows the installation of Pip packages. The following shows you how to install a version of Conda, Miniconda, which allows you to install packages as needed, versus Anaconda, which pre-installs many packages that you may not need.

1. Goto https://docs.anaconda.com/free/miniconda/miniconda-install/ 
![image-14](https://github.com/user-attachments/assets/46b4bd61-20fa-41e2-8d05-305a92664572)

2. Click on the *graphical installer* appropriate for your operating system (Windows, macOS, or Linux), and follow all installation instructions. Successful installation will result in the ability to run the command line app, *Anaconda Prompt (miniconda3)*:
![image-15](https://github.com/user-attachments/assets/5d88956d-b17d-4836-a08e-c74e1f171b56)

Using the command line app can be cumbersome during development and analysis. Instead, we will use the Visual Studio Code integrated development environment (IDE) and perform any package management tasks within the IDE.

## Part 2: The Visual Studio Code IDE

1. Goto https://code.visualstudio.com/Download
![image-16](https://github.com/user-attachments/assets/1aa95996-5a1a-4744-a226-36bd556fd421)

2. Click on the button to install the version appropriate for your operating system (Windows, Linux, or Mac) and follow all installation instructions. When finished, run the Visual Studio Code app:
![image-17](https://github.com/user-attachments/assets/e6fc1fdd-d7fc-4bc8-bff0-d497d76a8442)


## Part 3: Setting up an Environment for Analytics

1. Create a new folder named `analytics`, using your operating system's file manager; then open that folder in Visual Studio Code. Note: Your screen will look different from mine as I have been using Visual Studio Code for a while. 
![image-18](https://github.com/user-attachments/assets/93ab6210-2795-4748-a0ff-78214ef380ed)

2. Click View (menu) > Terminal (menu item). This brings up a terminal that you can use to create a conda environment, which will hold all the packages you will be using in this class.
![image-19](https://github.com/user-attachments/assets/7bd48f3c-6ec5-444a-a85c-346fe3aad27f)

3. Type **conda create --name analytics python=3.12** and accept all defaults. This will create an environment named `analytics` with the latest version of python (3.12 as of the writing of this page)
![image-20](https://github.com/user-attachments/assets/5e79e4ea-1ad6-4d33-b5c1-3213860046e1)

4. Type **conda activate analytics**
![image-21](https://github.com/user-attachments/assets/605c4da8-b3ad-417e-ad7f-1e5dcfbdd968)

Environments serve as dedicated spaces where you can store distinct sets of packages tailored to individual research projects. For instance, suppose you are conducting a research project on social networks. In this case, you might only need packages related to social network analysis. On the other hand, if you are working on an artificial intelligence (AI) research project, it would necessitate a different set of packages, specifically those designed for AI tasks. By using separate environments for each project, you can manage your packages more efficiently, ensuring that each project has access to the specific tools it needs without any unnecessary extras. This approach also helps prevent potential conflicts between packages required for different projects.

