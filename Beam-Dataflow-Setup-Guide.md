This guide takes you through the steps of creating a dev environment for Apache Beam and Dataflow. 

**1. Enable the Dataflow API** 
   * GCP Console -> Navigation Menu -> APIs & Services -> Add APIs and Services -> enter Dataflow in the search bar -> click Enable

**2. Create New Service Account** (IAM & admin (Navigation Menu) -> Service accounts -> Create Service Account)
   * Service account name: `beam`
   * Roles: Dataflow Admin, BigQuery Data Editor, BigQuery Job User, Storage Object Creator, Storage Object Viewer (Please double check and make sure you add all these roles!)
   * Create key, key type: JSON
   * Rename key file to `beam.json`
   * Download `beam.json` to your local machine
   * Click Done

**3. Create a Cloud Storage bucket** (Storage -> Browser -> Create Bucket)
   * Bucket name: `<group name>-<some unique suffix>` 
   * Storage class: Regional
   * Location: us-central1
   * Click Create
   * Create 3 folders inside your bucket: staging, temp, output
 
   Note:
   - bucket names are unique on GCP, that's why you'll need to add a unique suffix to your group 
   name. <br/>
   - the 3 folders, staging, temp, output, are used by the WordCount example to store the output from the program. 

**4. Click on the GCP navigation menu on the left, and select Compute Engine.**<br/>
    Click `Create Instance`.<br/>
    These should be your settings:<br/>
    * Region: `us-central1 (Iowa)`<br/>
    * Machine type: use defaults<br/>
    * Boot Disk: `Debian GNU/Linux 9 (stretch)`<br/>
    * Service account: use default compute engine account<br/>
    * Click Create. <br/>
    Once the green checkmark shows up, start the instance by clicking the "SSH" button and selecting Open in 
browser window. This is the VM you will use for all of your Beam and Dataflow development.  


**5. From your SSH session, upload `beam.json` to your home directory on the VM.**


**6. In your home directory, open the .profile file and add these 4 lines to the bottom of the file:**<br/>
     `export PS1="$ "`<br/>
     `export PROJECT_ID="<project id>"`<br/>
     `export BUCKET="gs://<bucket name>"`<br/>
     `export GOOGLE_APPLICATION_CREDENTIALS="~/beam.json"`<br/>
   * Save and close the file<br/>
   * Run: `source .profile` on the shell<br/>

   (Note: There are no whitespaces before and after the '=' character):<br/>
   `<project id>` = Your GCP project ID (Remove the entire clause along with square brackets)<br/>
   `<bucket name>` = Your bucket name (Remove the entire clause along with square brackets)<br/>
   `<home directory>` = Your home directory, which can be found out by running `pwd` when you open the VM.


**7. Update the OS, install git, pip, and the Beam and Dataflow libraries**
   * Run these commands:<br/>
   `sudo apt-get update`<br/>
   `sudo apt install git`<br/>
   `sudo apt install python-pip`<br/>
   `pip install --user google-cloud-dataflow`<br/>

**8. Test your Apache Beam setup by running the Wordcount example in local mode using the Direct Runner**
   * `python -m apache_beam.examples.wordcount --output wordcount.out`
   * If you see any errors in stdout, stop and debug. 
   * Open `wordcount.out-00000-of-00001` and examine the output

**9. Test your Dataflow setup by running the Wordcount example in distributed mode using the Dataflow Runner**: Please do not replace $PROJECT_ID & $BUCKET with the names of your project ID and bucket name. $PROJECT_ID & $BUCKET are environment variables that will automatically be populated from your .profile after you run `source .profile`. If you get an error after running the following command stating that $PROJECT_ID and $BUCKET could not be recognized, then it is either because the spaces before and after the '=' character or you did not run `source .profile`. <br/>
    `python -m apache_beam.examples.wordcount \`<br/>
     `--project $PROJECT_ID \`<br/>
     `--runner DataflowRunner \`<br/>
     `--staging_location $BUCKET/staging \`<br/>
     `--temp_location $BUCKET/temp \`<br/>
     `--output $BUCKET/output`<br/> 
   * Open your Dataflow console, find the running job, and examine the job details. 
   * Open your GCS console, go to your bucket, open the 3 folders and view the contents of the files. 
   * If the wordcount job completed successfully, your Dataflow setup is complete. 

**VERY IMPORTANT, PLEASE READ:** BE SURE to stop your Compute Engine instance when you're done with it!! If you leave it running, it will eat up the credits given to you from the beginning of the year, and you will have issues using GCP later on!