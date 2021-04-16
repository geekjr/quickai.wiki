In the [previous](https://github.com/geekjr/quickai/wiki/Getting-Started-Image-Classification) tutorial, we trained a network that could identify between 2 different kids of cars. Here, we will use that model for inference. 

First create a new Python script called `image_classification_cars_prediction.py`. Open up that file and start by importing the `ImageClassificationPredictor` class from quickai:

```python
from quickai import ImageClassificationPredictor
```

Once you have imported that class, lets call it to make our prediction:
```python
predictions = ImageClassificationPredictor(
    "cars", 224, "img.jpg", [
        'Acura Integra Type R 2001', 'Acura RL Sedan 2012'])
print(predictions)
```

In the above line of code we call the `ImageClassificationPredictor` with `cars` as the `save`, `224` as `dims`, `img.jpg` as path, and `[
        'Acura Integra Type R 2001', 'Acura RL Sedan 2012']` as `classes`. `save` is the parameter that specifies the name of the model to load, `dims` is the dimensions the model needs for prediction(224 in the case of VGG16), `path` is the path of the image to use for prediction, and `classes` is a list of our classes. 

Now, go ahead and run `image_classification_cars_prediction.py`. After a few seconds you will see the predictions printed to the console!

