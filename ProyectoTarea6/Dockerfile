# Etapa 1: Construcción (Build)
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copiar solo el csproj y restaurar dependencias primero
COPY ["ProyectoTarea6.csproj", "./"]
RUN dotnet restore "ProyectoTarea6.csproj"

# Copiar el resto del código y compilar
COPY . .
RUN dotnet build "ProyectoTarea6.csproj" -c Release -o /app/build

# Etapa 2: Publicación (Publish)
FROM build AS publish
RUN dotnet publish "ProyectoTarea6.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Etapa 3: Imagen Final (Runtime)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
EXPOSE 8080
COPY --from=publish /app/publish .

# El punto de entrada usa el nombre de tu dll compilado
ENTRYPOINT ["dotnet", "ProyectoTarea6.dll"]