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

1. In Java servlet, we imported BlobstoreService which allows us to manage the creation and serving of large, immutable blobs to users and created blobKey for google storage file 
2. We have created an absolute URL using “createUploadUrl”  that can be used by a user to asynchronously upload a large blob.
3. getUploads method will return the blob key for any files that were uploaded, keyed by the upload form "name" field
4. When blob is not null we’ve stored image url and labels of image along with image blob and redirected this stored blob to jsp file so that we can import in jsp and display image and labels of an image.

Index.jsp: Here is where you can upload a picture and all of the stylings for the initial application page is here.

![Screen Shot 2021-04-14 at 6 59 48 PM](https://user-images.githubusercontent.com/65356966/114803086-ade14480-9d53-11eb-844e-37a5c8fee144.png)
labels.jsp: The results for the Upload.java are redirected to this view page and the styling is added here for the second page.

![Screen Shot 2021-04-14 at 7 00 06 PM](https://user-images.githubusercontent.com/65356966/114803136-c81b2280-9d53-11eb-8513-f9941959da2f.png)

Upload.java: This is a servlet that receives a request. After this request has been received it's modified as blob bytes, which is then processed in a method to fetch using the google cloud vision API.

## Deployed to GAE:
The following screenshots show how the application has been deployed to the Google App Engine.
1) Right-click on the project in Eclipse IDE and select 'Deploy to App Engine Standard'
![Screen Shot 2021-04-14 at 7 20 08 PM](https://user-images.githubusercontent.com/65356966/114804678-8b9cf600-9d56-11eb-980a-f114fb534917.png)

2) Select the project that has been created for label extraction which you already created one to enable Vision API in Google Cloud Platform.

![Screen Shot 2021-04-14 at 7 20 17 PM](https://user-images.githubusercontent.com/65356966/114804703-948dc780-9d56-11eb-88df-baad00ef185d.png)

3) Once the deployment is success, the Eclipse IDE console states: 'Deployed service [default] to: {URL}' which will be our URL.

![Screen Shot 2021-04-14 at 7 19 22 PM](https://user-images.githubusercontent.com/65356966/114804723-9ce60280-9d56-11eb-8ba0-fe86fade6206.png)
