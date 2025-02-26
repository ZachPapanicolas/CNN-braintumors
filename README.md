# CSCI 460, Brain Tumor Classification

Students are asked to construct the best deep learners they can to classify brain tumors in two different brain tumor datasets, then discuss the differences.

## The Two DataSets
Both datasets are available via Kaggle.  If you cannot get them, let me know and I will help you obtain the data.
* [Chakrabati Data](https://www.kaggle.com/navoneel/brain-mri-images-for-brain-tumor-detection)
* [BTD 2020](https://www.kaggle.com/ahmedhamada0/brain-tumor-detection)

The two data sets are already on Hopper in `/data/csci460`

One easy way to work with these on Hopper without having to copy them (they are large) is to create a *symbolic link* to them.  Change into your project directory on hopper, then type the following:
```
ln -s /data/csci460/Chakrabarty/  Chakrabarty
ln -s /data/csci460/BTD/  BTD
```

Now there are *links* to those directories inside your project directory.  To your program, it will look like those are subdirectories, but no files were copied.


## Provided Code
I have given you a fully-functional program written in Python 3 that uses Tensor Flow 2 to build a simple CNN to classify the Chakrabati data.  It is not a very effective learner, but it gives you an idea where to start.  My code assumes that you have expanded the Chakrabarty data into a subdirectory called Chakrabarty.

If you want to use *TensorFlow2* on Hopper, you'll have to create a virtual environment and install TF into it.  Do the following *once*:

```
python3 -m venv --system-site-packages ~/tensorflow
source ~/tensorflow/bin/activate
pip3 install --upgrade tensorflow
```

After that, you'll need to load the TF environment each time you want to use it:

```
source ~/tensorflow/bin/activate
```

## Project Objective
Your task is to construct the best deep learning models you can *for each* data set.  The two models may not be (and probably wont be) the same.  Find the best model you can for each dataset.  They may not be the same, and you not be able to treat the data in exactly the same way.  One dataset makes training and testing sets clear, while the other does not.  Try to make sure you are making the fairest comparisons you can given the data.  Write a short report that provides those results, then compare the two results in terms of their generalization performance, as well as the underlying data itself.  **Note:** One data set is more challenging than the other.

Your report must answer these critical questions (at least):
*  Which is data set is more difficult and why? 
*  What properties of the data set make it harder to solve?
*  How did that inform your architecture and metaparameter choices?
*  In general:  Why did you make the archtecture choices that you made fo *both* data sets?
*  What advice do you have to future researchers to better address the data challenges here?
*  What are some of the ethical implications of using machine learning for tasks such as this?

## Submission
Submit your code via GitHub.  Make sure you have committed and pushed your code prior to the submission deadline.  For your report, you may include it in your repo or post in in BlackBoard (whatever is your preference) -- but make sure to tell me where it is.

## Do Your Own Coding
To be clear:  You are responsible for implementing this.  You *cannot* coordinate or communicate with others or copy code off the Internet, do not use AI bots.  This is *your own* work.  Copying other people's source code without permission is considered *plagiarism*.

