# Prerequisites
- SSH Key
- Golang
- VSCode
- Git
- NodeJs
- Vue
- Vuetify
- Angular
- Ionic

# Messaging System
```
docker run -p 4222:4222 -ti nats:latest
```

# MongoDb System
```
docker run -v ~/projects/database/mongodb:/bitnami/mongodb -p 27017:27017 bitnami/mongodb
```

# Pdf Converter
```
docker run -d -p 32793:80 openlabs/docker-wkhtmltopdf-aas
```

# Uprate Git Config
Add the following to the top of `/home/{user}/.gitconfig` file:
```
[url "git@ssh.dev.azure.com:v3/Uprate/Diary/diary"]
	insteadOf = https://dev.azure.com/Uprate/Diary/_git/diary
[url "git@ssh.dev.azure.com:v3/Uprate/Fluid/fluid"]
	insteadOf = https://dev.azure.com/Uprate/Fluid/_git/fluid
```

# Services
First we must compile embedded resources and application meta information, by running:
```
go generate
```

The you can execute the service for help via:
```
go run main.go
```
_**Note:** The service will print out help about itself and how to consume its functions._