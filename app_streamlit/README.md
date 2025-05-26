# création env avec pyenv-virtualenvwrapper
pyenv virtualenvwrapper
mkvirtualenv streamlit-env
pip install streamlit pandas requests pyarrow

# lancement streamlit
streamlit run app.py


# création submodule référencé dans le repo principal :
cd openclassrooms/projets/projet_7
git rm -r --cached app_API
cd app_APIgi
git init
git add .
git commit -m "Initial commit"
git remote add origin git@github.com:mijkami/oc_p7_app_api.git
git push origin main
cd .. (/projet_7)
git submodule add git@github.com:mijkami/oc_p7_app_api.git app_API
git commit -m "Add app_API submodule"
git push origin main

# cloner projet_7 avec submodules
# à vérifier
git clone --recurse-submodules git@github.com:mijkami/oc_p7_app_api.git