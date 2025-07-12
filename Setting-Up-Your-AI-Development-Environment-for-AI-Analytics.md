
## Steps for Setting Up your Development Environment for AI Analytics

Doing AI analysis is most easily done in Visual Studio Code, using the Python programming language and the Conda package manager. 

Many AI tools require the latest packages, which are available on conda-forge, versus the default channel. Execute the following code in a Visual Studio Code terminal window to get the latest packages:

``` bash
# Add conda-forge to your channels
conda config --add channels conda-forge
conda config --add channels nvidia
conda config --add channels huggingface

# Set channel_priority to strict
# conda config --set channel_priority strict # Don't to this anymore
```

To set up your analysis environment to use, first go to:

https://pytorch.org/get-started/locally/

And select the parameters that correspond to your computer capabilities. In the following example, we selected the Stable build, for the Linux operating system, using Conda as the package manager, and Python as the language. We assumed that the computer did not have an Nvidia graphics card so we selected CPU as the compute platform:

<img width="1150" height="384" alt="image" src="https://github.com/user-attachments/assets/bf8de486-6d1d-4faa-9adf-b361f444abdb" />

However, and this is very important, **if you do have an Nvidia graphics card, you should select the highest version of CUDA supported by your card**. The substantial increase in speed for your AI, is very much worth it.

Highlight, then copy and paste the text in the Run this Command box into your visual studio code terminal window to complete the installation:

![image](https://github.com/user-attachments/assets/a9e7bbb9-a91e-4c43-abfc-b893a5363d3f)

Next, install the transformers package from the conda-forge channel:

``` bash
conda install transformers -c conda-forge
```

Finally, install the sentence transformers package:

```bash
conda install -c conda-forge sentence-transformers
```

At any point in time, if you want to know what version of a package you have do a `conda list`.  For example, to see what version of transformers, you would do:
``` bash
(Analytics) professorf$ conda list transformers                                                                       
# packages in environment at /home/professorf/miniconda3/envs/SLAM:                                                                               
#
# Name                    Version                   Build  Channel
sentence-transformers     2.6.1              pyhd8ed1ab_0    conda-forge
transformers              4.39.2             pyhd8ed1ab_0    conda-forge
```