## How to run Kaggle notebooks.

Kaggle offers docker image(s) that includes almost all data science packages included. These images are used to run Kaggle Notebooks or Scripts.

The Kaggle CLI/API does not have a way to run a notebook, instead it has APIs to get results. What is required in Koi is to run a single notebook, with a few tweaks

- The notebook should be run against the dockerized version of Jupyter (using Kaggle docker image)
- The notebook expects to read inputs and write outputs back to certain folders.
  - Kaggle assumes that inputs are read from `../input` folder
  - outputs are written to the same folder (e.g. `./output.csv`)
  - See [example](https://www.kaggle.com/szamil/where-is-my-output-file)
  - Some notebooks make the assumption that the root path is `/kaggle` and inputs are relative to that (e.g. `/kaggle/input`.
- The notebook is "run" by invoking the `jupyter nbconvert` command, which runs the notebook to convert it into a different format. In our case, the format should be 'notebook'.
- The code that calls the command should 
  - first get the input data and write it to the `input` folder
  - run `nbconvert`
  - grab the generated output files and return them as Assets.

### Example of the command line arg

Prior to running this:
- create the directory `/tmp/working`
- copy the notebook `test.ipynb` to `/tmp/working`
- copy the input files read by `test.ipynb` to `/tmp/working`

`docker run -v /tmp/working:/tmp/working -w=/tmp/working -p 8888:8888 --rm  kaggle/python jupyter nbconvert --to notebook --inplace --execute test.ipynb ` 
