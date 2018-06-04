# AK v2, sans forcément docker

* Utiliser la branche v2 de ak
* Conseillé de travailler dans un virtualenv
* dans ak repository, installer la version de dev `pip install -e .`
* ailleurs dans votre env, `ak` est disponible
* `ak migrate` prend comme argument le fichier `buildout.cfg` et produit le fichier `spec.yaml`
* rajouter au fichier `spec.yaml` la branche d'odoo
* `ak build` prend comme argument le fichier `spec.yaml` et produit le fichier `repo.yaml`
* ensuite `pip install git-agregator`
* `gitaggregate -c repo.yaml` telecharge les branches requises
* `ak build --links`, print entre autres l'addons path
* mettre le path dans le fichier de config
* installer odoo depuis les sources ainsi : `pip install -e .` dans votre env


