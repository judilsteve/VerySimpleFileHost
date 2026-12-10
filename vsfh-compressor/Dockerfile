FROM mcr.microsoft.com/dotnet/sdk:11.0 AS builder

# NativeAOT build deps
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    clang zlib1g-dev

RUN mkdir /app
WORKDIR /app

COPY Program.cs .
COPY VerySimpleFileHostCompressor.csproj .

RUN dotnet publish \
    -o publish \
    -c Release \
    -p:PublishTrimmed=true \
    -p:PublishAot=true \
    -p:TreatWarningsAsErrors=true

FROM mcr.microsoft.com/dotnet/runtime-deps:11.0

COPY --from=builder /app/publish /app

ENTRYPOINT [ "/app/VerySimpleFileHostCompressor" ]
