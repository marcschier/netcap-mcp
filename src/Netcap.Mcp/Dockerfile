FROM mcr.microsoft.com/dotnet/aspnet:10.0.16@sha256:482bca7e7729e4a3231f67968b91a9ae167943e8d9f1c9b3e8f4ec0216c3afeb AS base
RUN apt-get update -y \
    && apt-get install -y --no-install-recommends apt-utils \
    && echo 'debconf debconf/frontend select Noninteractive' | debconf-set-selections \
    && apt-get install -y --no-install-recommends libpcap-dev bash net-tools \
    && rm -rf /var/lib/apt/lists/*
USER root:root
WORKDIR /app

FROM mcr.microsoft.com/dotnet/sdk:11.0.101@sha256:d50f6bd1a60bcc7a16eb0ea542e5663a7ddba5308a35f106c53e5c4465873831 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["Directory.Build.props", "Directory.Packages.props", "version.json", "./"]
COPY ["src/Netcap/", "src/Netcap/"]
COPY ["src/Netcap.Mcp/", "src/Netcap.Mcp/"]
RUN dotnet restore "src/Netcap.Mcp/Netcap.Mcp.csproj" \
    -s https://api.nuget.org/v3/index.json

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "src/Netcap.Mcp/Netcap.Mcp.csproj" \
    -c $BUILD_CONFIGURATION -f net10.0 -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
EXPOSE 3001
ENTRYPOINT ["dotnet", "Netcap.Mcp.dll", "--http", "--port", "3001"]
