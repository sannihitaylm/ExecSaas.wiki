Discussing the code in detail and how it works and how its deployed to GAE

1. Firstly, create the Java Maven Project in Eclipse. Along with the appropriate dependencies in the pom.xml file that is created. Dependencies like the Artifact ID are necessary for the detection of labels.

![Screen Shot 2021-04-11 at 7 42 04 PM](https://user-images.githubusercontent.com/65356966/114333885-3e264c00-9afe-11eb-9455-b91088d70f21.png)

2. Then, the Google Cloud Console has to be configured appropriately. By firstly creating a new project and giving it an appropriate name like so. 

![create proj ](https://user-images.githubusercontent.com/65356966/114334049-9cebc580-9afe-11eb-9608-169318a69535.png)

3. Then Enabling the Cloud Vision API.

![enable CVapi](https://user-images.githubusercontent.com/65356966/114334106-bab92a80-9afe-11eb-8817-ff57e4fdc1fd.png)

4. Then we go onto creating the service account by going to the Create Service Page and select our project. Then grant service account to access the project.

![Screen Shot 2021-04-11 at 7 49 43 PM](https://user-images.githubusercontent.com/65356966/114334274-14b9f000-9aff-11eb-8614-bfe571b056c4.png)

![Screen Shot 2021-04-11 at 7 52 11 PM](https://user-images.githubusercontent.com/65356966/114334445-6bbfc500-9aff-11eb-9568-4c895507bc5e.png)

5. Then we authenticate with the service account and verify the service account status.

![Screen Shot 2021-04-11 at 7 50 58 PM](https://user-images.githubusercontent.com/65356966/114334564-a6296200-9aff-11eb-85f5-9d4c5ee035a9.png)


![Screen Shot 2021-04-11 at 7 54 43 PM](https://user-images.githubusercontent.com/65356966/114334608-c5c08a80-9aff-11eb-945b-9bb0b65c0e8e.png)

6. Navigating to the Keys tab, we create a key so we could request the vision API from the application.

![Screen Shot 2021-04-11 at 7 55 54 PM](https://user-images.githubusercontent.com/65356966/114334678-ee488480-9aff-11eb-9af0-a5721c22f936.png)

## About the application access pages along with the correlated servlets.

Index.jsp: Here is where you can upload a picture and all of the stylings for the initial application page is here.

<img width="1347" alt="Screen Shot 2021-04-10 at 11 31 09 AM" src="https://user-images.githubusercontent.com/65356966/114280904-4d1ed880-99f0-11eb-97e5-3444f2f56982.png">

labels.jsp: The results for the Upload.java are redirected to this view page and the styling is added here for the second page.

![Screen Shot 2021-04-10 at 11 34 56 AM](https://user-images.githubusercontent.com/65356966/114281009-cc141100-99f0-11eb-88fa-b2fdad8d5aaa.png)


Upload.java: This is a servlet that receives a request. After this request has been received it's modified as blob bytes, which is then processed in a method to fetch using the google cloud vision API.

## Deployed to GAE:
The following screenshots show how the application has been deployed to the Google App Engine.
1)![gae2](https://user-images.githubusercontent.com/65356966/114281877-ccfb7180-99f5-11eb-93e2-665d6cb93d17.png)

2)![gae3](https://user-images.githubusercontent.com/65356966/114281880-cf5dcb80-99f5-11eb-9cd2-8d1fea7c6f53.png)

3)![GAE 1](https://user-images.githubusercontent.com/65356966/114281876-cb31ae00-99f5-11eb-85c7-f383f7ce703c.png)