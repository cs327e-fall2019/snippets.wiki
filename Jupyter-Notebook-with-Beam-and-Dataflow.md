* Go to AI Platform and start a Python Jupyter Notebook instance. 
* When the instance comes up, click on the OPEN JUPYTERLAB link. 
* Bring up a terminal window by going to File -> New -> Terminal. 

* At the prompt, enter these commands in order:

`$ pip2 install --upgrade virtualenv`  <br/> 
`$ virtualenv -p python2 beam_venv_dir` <br/>
`$ source beam_venv_dir/bin/activate` <br/>
`$ echo $VIRTUAL_ENV` <br/>

Make sure you get this output from echo: <br/>
`/home/jupyter/beam_venv_dir` <br/>

Set up Apache Beam Python. **Make sure the virtual environment is activated when you run setup.py** <br/>
`$ git clone https://github.com/apache/beam` <br/>
`$ cd beam/sdks/python` <br/>
`$ python setup.py install` <br/>

Install a kernel for the virtual environment you've just created. **Make sure the virtual environment is activated when you do this. ** <br/>
`$ python -m pip install ipykernel` <br/>
`$ python -m ipykernel install --user --name beam_venv_kernel --display-name "Python (beam_venv)"` <br/>
`$ jupyter kernelspec list` <br/>
