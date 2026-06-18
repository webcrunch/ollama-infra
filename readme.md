# Ollama Infra Structure (`ollama-infra`)

Detta repo hanterar den centrala AI-infrastrukturen på servern som en fristående mikrotjänst. Genom att separera AI-modellerna (Ollama) från specifika applikationsrepon (som `budget-app`) uppnås en mer robust, resurseffektiv och skalbar DevOps-arkitektur.

Tjänsten ansluter till ett delat externt Docker-nätverk (`ai-bridge`), vilket gör att flera oberoende applikationer eller automationsflöden (t.ex. n8n) kan anropa samma AI-modeller utan att köra dubbla instanser.

## Arkitektur & Fördelar

- **Resursisolering:** Ollama är begränsat till max 5 CPU-kärnor och 12 GB RAM via Docker Compose `deploy.resources.limits` för att skydda serverns stabilitet.
- **Snabbare Pipelines:** Ändringar i applikationskod kräver inte omstart av tunga AI-containrar, vilket sparar byggtid och skyddar modellernas lokala lagring.
- **Centraliserad AI-motor:** Flera tjänster på samma VPS delar på resurserna på ett smidigt sätt via det externa nätverket.

## Förutsättningar

Innan du kör igång måste det externa Docker-nätverket existera på din maskin/VPS:

```bash
docker network create ai-bridge
```

## Komma igång

1. Klona detta repo till din server.
2. Starta infrastrukturen:

```bash
docker compose up -d
```

### Automatisk initialisering
Vid första uppstart kommer containern `ollama-init` att automatiskt vänta in att Ollama-servern är redo och sedan ladda ner följande modeller:
- `llama3.2` (Optimerad för snabbhet och mindre payloads)
- `llama3.1` (För mer avancerad språkbehandling)

När nedladdningen är klar stänger `ollama-init` ner sig själv (`restart: "no"`), medan huvudtjänsten `ollama` fortsätter rulla i bakgrunden.

## Integrera med andra applikationer

För att ansluta en applikation i ett annat repo (t.ex. ett .NET Minimal API) till denna instans, se till att applikationens `docker-compose.yml` inkluderar det externa nätverket:

```yaml
networks:
  ai-bridge:
    external: true
```

Och konfigurera din miljövariabel/anslutningssträng i applikationen till:
```env
OLLAMA_URL=http://ollama:11434
```

## Resurshantering & Loggar
Logg-rotation är konfigurerad till max `10m` per fil och högst 3 filer för att förhindra att serverns hårddisk fylls upp över tid under intensiva AI-anrop.
