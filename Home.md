# Building a Scalable Cloud Run Application with Continuous Deployment: Integrating Streamlit Framework and Vertex AI Gemini API

> [Expired Today's Demo](https://gemini-io-ilorin-y3f7wyhhxq-uc.a.run.app/) will remain live 20 minutes after this session. Play with it and tag me with amazing creativity you put in on X(twitter) at **@taiwrash**

>

> [See Intro Slides Here](https://docs.google.com/presentation/d/14YkeVYwnRQF2qcXfwlEBbRiWVDBkBHqCklV5lUcQibE/edit?usp=sharing)

|           |                                                |
| --------- | ---------------------------------------------- |
| Author(s)       |                                        |
| 1. [Lavi Nigam](https://github.com/lavinigam-gcp)      |     |
| 2. [Rasheed Mudasiru](https://github.com/Taiwrash) |         |

This application demonstrates a Cloud Run application that uses the [Streamlit](https://streamlit.io/) framework with a demo on continous deployment with GitHub.

Sample screenshots and video demos of the application are shown below:

## Application screenshots

<img src="https://storage.googleapis.com/github-repo/img/gemini/sample-apps/gemini-streamlit-cloudrun/assets/gemini_pro_text.png" width="50%"/>

## PART 1: Run the Application locally (on Cloud Shell)

> NOTE: **Before you move forward, ensure that you have followed the instructions in [SETUP.md](/SETUP.md).**
> Additionally, ensure that you have cloned this repository and you are currently in the `taiwrash-gio-2024-demo` folder. This should be your active working directory for the rest of the commands.


<img width="1185" alt="Screenshot 2024-06-22 at 10 47 15" src="https://github.com/Taiwrash/taiwrash-gio-2024-demo/assets/49725691/b8313840-2574-4d70-9f57-fc0256564731">

- Use this Command
```bash
git clone https://github.com/Taiwrash/taiwrash-gio-2024-demo.git \
   && cd taiwrash-gio-2024-demo/
   ```

To run the Streamlit Application locally (on cloud shell), we need to perform the following steps:


1. Setup the Python virtual environment and install the dependencies:

   In Cloud Shell, execute the following commands:

   ```bash
   python3 -m venv gemini-io-ilorin
   source gemini-io-ilorin/bin/activate
   pip install -r requirements.txt
   ```

2. Your application requires access to two environment variables:

   - `GCP_PROJECT` : This the Google Cloud project ID.
   - `GCP_REGION` : This is the region in which you are deploying your Cloud Run app. For e.g. us-central1.

   These variables are needed since the Vertex AI initialization needs the Google Cloud project ID and the region. The specific code line from the `app.py`
   function is shown here:
   `vertexai.init(project=PROJECT_ID, location=LOCATION)`

   In Cloud Shell, execute the following commands:

   ```bash
   GCP_PROJECT=<Project ID>
   GCP_REGION=<Region>
   ```

3. To run the application locally, execute the following command:

   In Cloud Shell, execute the following command:

   ```bash
   streamlit run app.py \
     --browser.serverAddress=localhost \
     --server.enableCORS=false \
     --server.enableXsrfProtection=false \
     --server.port 8080
   ```

The application will startup and you will be provided a URL to the application. Use Cloud Shell's [web preview](https://cloud.google.com/shell/docs/using-web-preview) function to launch the preview page. You may also visit that in the browser to view the application. Choose the functionality that you would like to check out and the application will prompt the Vertex AI Gemini API and display the responses.

## PART 2: Build and Deploy the Application to Cloud Run

> NOTE: **Before you move forward, ensure that you have followed the instructions in [SETUP.md](/SETUP.md).**
> Additionally, ensure that you have cloned this repository and you are currently in the `taiwrash-gio-2024-demo` folder. This should be your active working directory for the rest of the commands.

To deploy the GEMINI API, Streamlit Application in [Cloud Run](https://cloud.google.com/run/docs/quickstarts/deploy-container), we need to perform the following steps:

1. Your Cloud Run app requires access to two environment variables:

   - `GCP_PROJECT` : This the Google Cloud project ID.
   - `GCP_REGION` : This is the region in which you are deploying your Cloud Run app. For e.g. us-central1.

   These variables are needed since the Vertex AI initialization needs the Google Cloud project ID and the region. The specific code line from the `app.py`
   function is shown here:
   `vertexai.init(project=PROJECT_ID, location=LOCATION)`

   In Cloud Shell, execute the following commands:

   ```bash
   export GCP_PROJECT='<Your GCP Project Id>'  # Change this
   export GCP_REGION='us-central1'             # If you change this, make sure the region is supported.
   ```
<img width="1185" alt="Screenshot 2024-06-22 at 10 47 15" src="https://github.com/Taiwrash/taiwrash-gio-2024-demo/assets/49725691/358d1102-d371-4279-b8d8-ede4204eeeaa">

2. Now you can build the Docker image for the application and push it to Artifact Registry. To do this, you will need one environment variable set that will point to the Artifact Registry name. Included in the script below is a command that will create this Artifact Registry repository for you.

![image](https://github.com/Taiwrash/taiwrash-gio-2024-demo/assets/49725691/2a8ce747-aba1-4ba8-8803-420db87a609e)

   In Cloud Shell, execute the following commands:

   ```bash
   AR_REPO='gemini-repo'
   SERVICE_NAME='gemini-io-ilorin' 
   gcloud artifacts repositories create "$AR_REPO" --location="$GCP_REGION" --repository-format=Docker
   gcloud builds submit --tag "$GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$AR_REPO/$SERVICE_NAME"
   ```
<img width="1222" alt="Screenshot 2024-06-22 at 11 01 46" src="https://github.com/Taiwrash/taiwrash-gio-2024-demo/assets/49725691/db115a5b-2117-4d50-99ef-62b6bfcf7537">

3. The final step is to deploy the service in Cloud Run with the image that we had built and had pushed to the Artifact Registry in the previous step:

   In Cloud Shell, execute the following command:

   ```bash
      gcloud run deploy "$SERVICE_NAME" \
      --port=8080 \
      --image="$GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$AR_REPO/$SERVICE_NAME" \
      --allow-unauthenticated \
      --region=$GCP_REGION \
      --platform=managed  \
      --project=$GCP_PROJECT \
      --set-env-vars=GCP_PROJECT=$GCP_PROJECT,GCP_REGION=$GCP_REGION
   ```
![Uploading Screenshot 2024-06-22 at 11.12.13.png…]()

On successful deployment, you will be provided a URL to the Cloud Run service. You can visit that in the browser to view the Cloud Run application that you just deployed. Choose the functionality that you would like to check out and the application will prompt the Vertex AI Gemini API and display the responses.

Congratulations! You just complete part two of the demo. You have successfully deployed the Gemini API app application to Cloud Run.

![Congrats, now on cloudrun](https://github.com/Taiwrash/taiwrash-gio-2024-demo/assets/49725691/496f6be0-d22e-49c2-b9cd-e3a728959daa)


## PART 3: Continuous Deployment with GitHub Actions

#### Deploy from the Repository

1. **Navigate to Cloud Run**:
   - Open the Google Cloud Console and go to Cloud Run.

2. **Create a New Service**:
   - Click `Create service` to open the Create service form.

3. **Set Up Continuous Deployment**:
   - In the form, select `Continuously deploy from a repository`.
   - Click `Set up Cloud Build`.

4. **Configure the Repository**:
   - In the right panel, under `Repository`, select your newly created repository.
   - If you haven't authenticated yet, use the `authenticate` link under the Repository Provider field to log in.

5. **Confirm Repository Interaction**:
   - Check the confirmation agreement about GitHub and Google Cloud interactivity.
   - Click `Next`.

6. **Select Build Type**:
   - Under `Build Type`, select `Docker` and fill the inputs accordingly.
   - Click `Save`.

7. **Complete the Service Form**:
   - Confirm the name of the service, which will be auto-populated with the repository name.
   - In the `Region` dropdown menu, select the region for your service.
   - Under `Authentication`, select `Allow unauthenticated invocations`.

8. **Deploy the Service**:
   - Click `Create` to deploy the sample repository to Cloud Run.
   - Wait for the deployment to complete.

9. **Run the Deployed Container**:
   - Click the displayed URL link to run the deployed container.

#### Update the Service

1. **Make Changes to the Code**:
   - Push a commit to the main branch of your repository.

2. **Refresh the Cloud Run Service**:
   - Refresh the Cloud Run service page to see the status of the update.

<img width="1204" alt="Screenshot 2024-06-22 at 11 14 48" src="https://github.com/Taiwrash/taiwrash-gio-2024-demo/assets/49725691/ea066382-1cb9-4652-a7e9-29a44f669fe2">


#### Congratulations!

You have successfully deployed your application to Cloud Run from a git repository. Cloud Run automatically scales your container to handle incoming requests and scales down when demand decreases. You only pay for the CPU, Memory, and Networking resources consumed during request handling.

![Finally, you did it](https://github.com/Taiwrash/taiwrash-gio-2024-demo/assets/49725691/82356b92-c041-4fef-b281-a1e3f50500e3)


### Conclusion and Resource

1. [Deploy a Streamlit App Integrated with Gemini Pro on Cloud Run](https://www.cloudskillsboost.google/catalog_lab/31183)


> NOTE: This is an improvement on the project [Lavi Nigam](https://github.com/lavinigam-gcp)
>
> Like this work by clicking on the [STAR](https://github.com/Taiwrash/taiwrash-gio-2024-demo) icon at the top right corner of the page. Also, you can follow us on X(twitter) [Rasheed](https://x.xom/taiwrash) to get updates on our latest projects.
> Subscribe to my [Youtube Channel](https://www.youtube.com/@Taiwrash/streams)