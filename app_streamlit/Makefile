# Nom de l'image Docker
IMAGE_NAME = streamlit-app
NETWORK_CONTAINER = streamlit_container

# Port sur lequel l'API sera accessible
API_PORT = 8501



# Commande pour construire l'image Docker
build:
	docker build -t $(IMAGE_NAME) .

# Commande pour exécuter le conteneur Docker
run:
	docker run -p $(API_PORT):$(API_PORT) $(IMAGE_NAME)

run_network:
	docker run -d --network my_network --name streamlit_container -p $(API_PORT):$(API_PORT) $(IMAGE_NAME)

# Commande pour arrêter et supprimer le conteneur Docker
stop:
	docker stop $(IMAGE_NAME) || true
	docker rm $(IMAGE_NAME) || true

stop_network:
	docker stop $(NETWORK_CONTAINER)
	docker rm $(NETWORK_CONTAINER)

# Commande pour reconstruire et relancer le conteneur Docker
rebuild:
	make stop
	make build
	make run

rebuild_network:
	make stop_network
	make build 
	make run_network

# Commande pour nettoyer les images et conteneurs Docker
clean:
	docker rmi $(IMAGE_NAME) || true

