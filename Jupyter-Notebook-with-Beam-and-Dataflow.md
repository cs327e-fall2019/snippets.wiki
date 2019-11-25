* Go to AI Platform and start a Python Jupyter Notebook instance. 
* When the instance comes up, click on the OPEN JUPYTERLAB link. 
* Bring up a terminal window by going to File -> New -> Terminal. 

* At the prompt, enter these commands in order:

`$ pip2 install --user --upgrade virtualenv`  <br/> 
`$ virtualenv -p python2 beam_venv_dir` <br/>
`$ source beam_venv_dir/bin/activate` <br/>
`$ echo $VIRTUAL_ENV` <br/>

* Make sure you get this output from echo: <br/>
`/home/jupyter/beam_venv_dir` <br/>

* Install Apache Beam Python. **Make sure the virtual environment is activated when you run install** <br/>
`$ pip install apache_beam` <br/>

* Install an ipykernel for the virtual environment you've just created. **Make sure the virtual environment is activated when you do this.**  <br/>
`$ python -m pip install ipykernel` <br/>
`$ python -m ipykernel install --user --name beam_venv_kernel --display-name "Python (beam_venv)"` <br/>
`$ jupyter kernelspec list` <br/>

* Make sure you see `beam_venv_kernel` in the list of available kernels:<br/>

`Available kernels: <br/>
  beam_venv_kernel    /home/jupyter/.local/share/jupyter/kernels/beam_venv_kernel <br/>
  python2             /home/jupyter/beam_venv_dir/share/jupyter/kernels/python2 <br/>
  python3             /usr/local/share/jupyter/kernels/python3` <br/>


* Initialize your gcloud environment: <br/>
`$ gcloud init` <br/>
choose 1 (to choose the default compute engine account) <br/>
choose 1 (to select your current project) <br/>
choose n (don't configure a default compute region) <br/>

* Install the required google cloud modules. **Make sure the virtual environment is activated when you do this**. <br/>
`$ python -m pip install --upgrade apache-beam[gcp]` <br/>
`$ python -m pip install --upgrade google-cloud-storage` <br/>
`$ python -m pip install --upgrade google-cloud-dataflow` <br/>

Make sure you see `Successfully installed google-cloud-storage-1.23.0` from the second install and `Successfully installed apache-beam-2.5.0` from the third install. 

Create a Python `beam_venv` notebook:
* File -> New Launcher -> Python (beam_venv) Notebook <br/>