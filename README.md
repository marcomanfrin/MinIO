# MinIO Demo Project

Progetto demo Spring Boot per l'integrazione con MinIO, un object storage compatibile con Amazon S3.

## Descrizione

Questa applicazione fornisce API REST per gestire l'upload, il download e la visualizzazione di file utilizzando MinIO come sistema di storage. È costruita con Spring Boot 4.0.1 e Java 21.

## Prerequisiti

- Java 21
- Maven 3.x
- Docker e Docker Compose (per avviare MinIO)

## Architettura

Il progetto è composto da:

- **MinioApplication.java**: Classe principale dell'applicazione Spring Boot
- **MinioConfig.java**: Configurazione del client MinIO
- **ControllerMinio.java**: REST Controller con endpoint per upload, download e visualizzazione file

## Configurazione

### Avvio di MinIO con Docker

Il progetto include un file `docker-compose.yaml` per avviare MinIO localmente:

```bash
docker-compose up -d
```

MinIO sarà disponibile su:
- API: http://localhost:9000
- Console Web: http://localhost:9001

Credenziali di default:
- Username: `admin`
- Password: `adminpassword`

### Configurazione applicazione

Le seguenti proprietà possono essere configurate in `application.properties` o `application.yml`:

```properties
minio.url=http://localhost:9000
minio.access-key=minioadmin
minio.secret-key=minioadmin
minio.bucket-name=mybucket
```

Valori di default:
- URL: `http://localhost:9000`
- Access Key: `minioadmin`
- Secret Key: `minioadmin`
- Bucket Name: `mybucket`

**Nota**: Prima di utilizzare l'applicazione, è necessario creare il bucket `mybucket` tramite la console MinIO (http://localhost:9001) o tramite il client MinIO.

## Avvio dell'applicazione

### Con Maven

```bash
./mvnw spring-boot:run
```

### Build del progetto

```bash
./mvnw clean package
```

### Esecuzione del JAR

```bash
java -jar target/minio-0.0.1-SNAPSHOT.jar
```

## API Endpoints

### Upload File

Carica un file su MinIO.

**Endpoint**: `POST /files/upload`

**Content-Type**: `multipart/form-data`

**Parametri**:
- `file`: Il file da caricare (MultipartFile)

**Esempio con curl**:
```bash
curl -X POST http://localhost:8080/files/upload \
  -F "file=@/path/to/your/file.jpg"
```

**Risposta di successo**:
```
File uploaded successfully: file.jpg
```

### Download File

Scarica un file da MinIO (forza il download).

**Endpoint**: `GET /files/{filename}`

**Parametri**:
- `filename`: Nome del file da scaricare

**Esempio con curl**:
```bash
curl -X GET http://localhost:8080/files/PanteraRosa.jpg \
  --output downloaded-file.jpg
```

### Visualizza File

Visualizza un file nel browser (PDF, immagini, ecc.) senza forzare il download.

**Endpoint**: `GET /files/view/{filename}`

**Parametri**:
- `filename`: Nome del file da visualizzare

**Esempio con curl**:
```bash
curl -X GET http://localhost:8080/files/view/documento.pdf
```

**Esempio nel browser**:
```
http://localhost:8080/files/view/documento.pdf
http://localhost:8080/files/view/immagine.jpg
```

**Tipi di file supportati**:
- PDF: visualizzati direttamente nel browser
- Immagini (JPG, PNG, GIF, WebP): visualizzate inline
- Video (MP4, WebM): riproducibili nel browser
- Qualsiasi altro tipo di file con il corretto Content-Type

**Nota**: L'endpoint utilizza il `Content-Type` salvato durante l'upload per permettere al browser di visualizzare correttamente il file.

## Test con Postman

Il progetto include una collection Postman (`MinIO-API.postman_collection.json`) con esempi di chiamate API preconfigurate.

Per importarla:
1. Apri Postman
2. File → Import
3. Seleziona `MinIO-API.postman_collection.json`

## Gestione degli errori

L'applicazione gestisce i seguenti scenari di errore:

- **File vuoto**: Restituisce `400 Bad Request`
- **File non trovato**: Restituisce `404 Not Found`
- **Errori MinIO**: Restituisce `500 Internal Server Error` con messaggio di errore
- **Errori generici**: Restituisce `500 Internal Server Error`

## Dipendenze principali

- Spring Boot Starter Web MVC: 4.0.1
- MinIO Java Client: 8.5.7

## Struttura del progetto

```
minio/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── demo/
│   │           └── minio/
│   │               ├── MinioApplication.java
│   │               ├── MinioConfig.java
│   │               └── ControllerMinio.java
│   └── test/
│       └── java/
│           └── demo/
│               └── minio/
│                   └── MinioApplicationTests.java
├── docker-compose.yaml
├── pom.xml
└── README.md
```

## Licenza

Progetto demo per scopi educativi.