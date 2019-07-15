### Plan
* Convert DCM Format to jpeg or other image types:
https://www.kaggle.com/onealbao/dicom-to-jpeg-conversion-kernel
* Getting Started: A reference model framework for getting started on this dataset can be reviewed. https://www.kaggle.com/juliaelliott/siim-reference-model


### Running code locally
* Install conda
* Create a virtual environment (https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)
* Install pydicon library (https://anaconda.org/conda-forge/pydicom)
* https://pypi.org/project/opencv-python/
* Run the code
` python dicom-to-jpeg.py`


Note: Before running this code, copy your dicom images downloaded from kaggle competition site to dicom-images-test folder. You may change your folder name as per the need and update the path in the code.


### Google collab
* https://github.com/shashigharti/secure-ai/blob/master/week2/collab/dicom_to_jpeg_conversion_kernel.ipynb

Note: Upload images in google collab

### wget Dropbox link to vm
* Open Jupyter Notebook on your vm and open Terminal in the 'New' dropdown button
* Put in code: `wget -O siim.tar.gz "xxxx"` to download the dataset
* Put in code: `tar xvzf siim.tar.gz`to extract data

Note: xxxx is Shashi's Dropbox shared link
      <span style="color:red">!!! Remember to change `dl=0` to `dl=1`</span>