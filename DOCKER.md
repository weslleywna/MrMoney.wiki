BUILD DA IMAGEM:

Na pasta do Dockerfile e dos .csproj do projeto

`docker build -t nome-imagem -f Dockerfile .`

### CRIANDO E INICIANDO CONTAINER (somente HTTP):

(usar -e "ASPNETCORE_ENVIRONMENT=Development" para liberar o Swagger)

docker run --name NOME_CONTAINER -p 8000:80 -e "ASPNETCORE_ENVIRONMENT=Development" NOME_IMAGEM

### DOCKER RUN COM AS PORTAS HTTP E HTTPS LIBERADAS:

GERANDO CERTIFICADO:

`dotnet dev-certs https -ep $env:USERPROFILE.aspnet\https\aspnetapp.pfx -p SUA_SENHA`

`dotnet dev-certs https --trust`

INICIANDO CONTAINER:

`docker run --rm -it --name container --sig-proxy=false -p 8000:80 -p 8001:443 -e "ASPNETCORE_URLS=https://+;http://+" -e "ASPNETCORE_ENVIRONMENT=Development" -e "ASPNETCORE_HTTPS_PORT=8001" -e "ASPNETCORE_Kestrel__Certificates__Default__Password=SUA_SENHA" -e "ASPNETCORE_Kestrel__Certificates__Default__Path=/https/aspnetapp.pfx" -v $env:USERPROFILE\.aspnet\https:/https/ NOME_DA_IMAGEM`