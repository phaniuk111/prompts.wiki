You are analysing this monorepo to plan monitoring of EXTERNAL API availability.
Context: Spring Boot services on GKE (with Anthos Service Mesh / Istio), metrics exposed via
Spring Boot Actuator + Micrometer at /actuator/prometheus and scraped by GMP PodMonitoring.
We plan to rely on Spring's built-in "http.client.requests" metric (tag client.name = target host),
plus @Observed wrappers for SDK calls.

Do NOT modify any code. Only read and report. For every finding, give the file path and line number.
If something is not found, say "not found". Do not guess.

1. SERVICES
   - List every deployable service/module: name, path, build file, Spring Boot version, Java version.

2. OUTBOUND HTTP CLIENTS (per service)
   Find every use of: RestTemplate, RestClient, WebClient, Feign/@FeignClient, Retrofit,
   java.net.http.HttpClient, HttpURLConnection, OkHttpClient, Apache HttpClient (4.x and 5.x),
   WebServiceTemplate / JAX-WS / CXF (SOAP), gRPC channels.
   For each client, report:
   - How it is created:
     (a) from an injected Spring builder (RestTemplateBuilder, RestClient.Builder, WebClient.Builder), or
     (b) directly (new RestTemplate(), RestClient.create(), WebClient.create(), static builders, etc.).
     Mark (b) as "NOT INSTRUMENTED by http.client.requests".
   - Target host or base URL, and the config property it comes from. Flag any host containing "_".
   - Whether connect and read timeouts are set, and their values.
   - Auth: API key/header, Basic, OAuth2 client credentials, mTLS/JKS (keystore/truststore, SSL bundle), none.
   - Any custom request factory, interceptors, or retry/circuit-breaker wrappers (Resilience4j, Spring Retry).

3. THIRD-PARTY SDKs
   - From pom.xml / build.gradle files, list vendor SDK dependencies that call external services
     (e.g. AWS, Google Cloud, Azure, Stripe, Twilio, Salesforce, SendGrid, payment or identity providers).
   - For each SDK: where it is called (classes and methods), whether calls go through a Spring bean
     method that could carry @Observed, and whether the SDK lets you plug in a custom HTTP client
     (OkHttp or Apache HttpClient).

4. NON-HTTP EXTERNAL DEPENDENCIES
   - SFTP/FTP (JSch, Apache MINA, Spring Integration SFTP), SMTP, external Kafka/JMS/MQ,
     external databases or Redis. Where they are used and how they are configured.

5. OBSERVABILITY CONFIG (per service)
   - spring-boot-starter-actuator and micrometer-registry-prometheus present?
   - management.* properties: exposed endpoints, management port, base path,
     management.metrics.*, management.observations.*, percentiles-histogram, slo.
   - Any MeterFilter beans, ignoreTags, MeterRegistryCustomizer, or custom
     ClientRequestObservationConvention / ObservationPredicate (anything that changes or drops
     http.client.requests or the client.name tag).
   - @Observed usage, ObservedAspect bean, spring-boot-starter-aop present?
   - OpenTelemetry Java agent: Dockerfiles, JAVA_TOOL_OPTIONS, -javaagent, and OTEL_* env vars
     in Kubernetes manifests, Helm charts or Kustomize (especially OTEL_METRICS_EXPORTER and
     OTEL_EXPORTER_OTLP_ENDPOINT). Note which services and namespaces have it.
   - PodMonitoring / ClusterPodMonitoring resources: which services they select, and their port and path.
   - Istio/ASM: ServiceEntry resources for external hosts, and outboundTrafficPolicy settings.

6. SCHEDULING
   - @EnableScheduling, existing @Scheduled methods, ShedLock or other distributed locks.

OUTPUT FORMAT
A. A summary table, one row per service:
   service | Boot version | #HTTP clients (builder / direct) | SDKs used | actuator+prometheus exposed? | OTel agent? | PodMonitoring?
B. A table of every external dependency:
   service | external host or SDK | client type | builder or direct | timeouts set? | auth | file:line
C. A GAPS list, grouped and prioritised:
   1. Clients created directly (won't appear in http.client.requests).
   2. Clients with no timeouts.
   3. SDK calls needing an @Observed wrapper (suggest the bean method to annotate).
   4. Non-HTTP dependencies with no metrics.
   5. Hosts that may produce client_name="none" (underscores, custom URI handling).
   6. Config that drops or renames http.client.requests tags.
   7. Services without actuator/prometheus exposure or without PodMonitoring.
D. The exact grep/search patterns you used, so the results can be re-checked.
