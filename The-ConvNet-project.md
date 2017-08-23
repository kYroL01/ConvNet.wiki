The project is composed by two main modules:

* **my_alexnet_cnn.py** represents the nucleus of the project, where is the implementation of the AlexNet algorithm and the two function for _training_ and _testing_.

* **Dataset.py** implements the part for the dataset, in particular the _preprocessing_ of the images.

## Preprocessing
The preliminary operation must be done on the images of the dataset, invoking relative functions on _training_ and _testing_ set.

For training set: `python my_alexnet_cnn.py preprocessing_training -s`

For testing set: `python my_alexnet_cnn.py preprocessing_test`

In this way the functions takes images `.jp(e)g` and convert them into byte flow, linking images and labels.
Using the `cPickle` module [https://docs.python.org/2/library/pickle.html#module-cPickle](cPickle), we define a dump object representing images and labels as couple of bytes.
The `-s` option for _testing_ operates the shuffle of images during the process. This operation guarantee the total anonymity of the images for the training process, every time the dataset is modified.

## Training

Once the _preprocessing_ phase is completed, there's the **_training_** process, the most important and expensive part.
From command line we digit `python my_alexnet_cnn.py train -lr [...] -e [...] -ds [...]`

the [...] parts must be filled with numbers corrisponding to _learning rate_, _max epochs number_ and _display step_ (i.e. `0.001`, `100`, `10`).

Once the command is launching, the process begin and it could takes several hours (or maybe days), depending on the dimension of the dataset, the number of epochs and the power of the machine used to train the model (more GPUs, less time).

When the training process end, the built model is saved in a directory called `ckpt_dir`. This is necessary to restore the model every time we need to predict an image.

## Testing

The _testing_ phase is the last step, and it's our way to see if we create a good model or not.
After the model is restored and all the parameters are reloaded, the function starts the process.
An important thing to remember is that the test images is **NEVER** seen in the training step, because in that phase the location of images are different. So the test images in "new and few" than train images.

## Results

The results of Training and Testing are putted in a file called `FileLog.log`
The file show the _precison_, _recall_ and _f1-score_, giving us the accuracy of the model created.