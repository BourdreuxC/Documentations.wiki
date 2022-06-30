# Every ressources used in this project

Since it could be difficult to understand why some ressources may be needed in this project, here we will be presenting all of them with a quick explanation and their usage. All of them are created via the ARM template so you have the possiblity to go and check directly to Azure and see teh products.


![DATw](https://user-images.githubusercontent.com/53304520/176708992-71cb3dea-b66e-4831-86cb-3d620ca2ac5d.png)




## QnA Maker

We are using Azure QnA Maker to associate questions with their answers in previously trained model. </br>
The Cognitive Service allow us to interract with ou ressources through an API. This will allow us to add new elements to our Knowledge base and train then publish on our WebApp hosting our runtime.

### How does it work ?

To get more accurate informations go see the official documentation [here](https://docs.microsoft.com/fr-fr/azure/cognitive-services/qnamaker/overview/overview)

Basically through the interface you can associate questions and answers to be used to train a machine learning model.
![image](https://user-images.githubusercontent.com/53304520/176725745-c8338669-c56b-4ea7-90e8-6a5aa70876bd.png)

You can add as many questions variation to an answer as you want, this will be used to affine the model, and allow it to understand more informations about a question when asked. <br>

In this project when a question is asked, after a certain amount of time the replies are retrieved and used to update automaticaly the knowledge base
