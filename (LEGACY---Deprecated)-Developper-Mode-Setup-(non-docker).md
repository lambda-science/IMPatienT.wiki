# Developper Mode Setup (Conda+Poetry):

Note: This mode is deprecated, the preferred mode to have the correct developer environment to contribute is by using the docker method !

1. Install Tesseract package:    
   `sudo apt install gcc tesseract-ocr tesseract-ocr-osd tesseract-ocr-fra`  

2. Install Python if needed.
   ```bash
   wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
   chmod +x Miniconda3-latest-Linux-x86_64.sh
   ./Miniconda3-latest-Linux-x86_64.sh
   conda activate base
   ```
   Install Poetry env manager (with dvc)  
   ```bash
   conda install mamba
   mamba install -c conda-forge poetry dvc-ssh
   ```
4. Clone the repository and create the environnement:  
   `git clone https://github.com/lambda-science/MYO-xIA-App.git myoxia`    
   `cd myoxia`  
   `poetry config virtualenvs.in-project true`  
   `poetry install`
   
4. Activate the environnement  & install NLP model  
   `poetry shell`  
   Aditionally install Spacy NLP Model using:  
   `python -m spacy download fr_core_news_lg`  
   `python -m spacy download en_core_web_lg`  

5. Run the app with the boot developper script  
   `chmod +x dev_boot.sh`  
   `./dev_boot.sh`

6. Go to [127.0.0.1:5000/](http://127.0.0.1:5000/) in your web-browser and use the application. Developper account is: username: admin password: admin

### Optional:

You can pull our dev-data using dvc (in conda base env):
`dvc pull`
