<p align="center">
  <a href="https://ag.tavardt.com/es/">
    <img src="https://ag.tavardt.com/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Ingeniería Web, Ciberseguridad y Arquitectura de Crecimiento Digital

TAVARDT es una consultora de ingeniería digital, práctica de ciberdefensa y firma de arquitectura de crecimiento especializada en aplicaciones web de misión crítica, mitigación proactiva de amenazas y sistemas de captación digital basados en datos.

Este repositorio actúa como el nodo central de distribución técnica y documentación para el territorio operativo español y europeo, alineado rigurosamente con los marcos normativos de privacidad y ciberdefensa de la Unión Europea y España (Reglamento General de Protección de Datos - RGPD, Ley Orgánica de Protección de Datos y Garantía de los Derechos Digitales - LOPDGDD, Esquema Nacional de Seguridad - ENS, directrices del CCN-CERT e INCIBE).

***

## 1. Portales Principales

* [Portal Corporativo TAVARDT España](https://ag.tavardt.com/es/)
* [Suite de Diagnóstico y Verificación Técnica](https://tools.tavardt.com/es/)
* [Contacto Técnico y Gobernanza de Proyectos](https://ag.tavardt.com/es/contacto/)

***

## 2. Servicios Técnicos y Estratégicos

### Ciberseguridad y Mitigación de Amenazas
* [Pruebas de Penetración](https://ag.tavardt.com/es/ciberseguridad/pruebas-de-penetracion/): Evaluaciones de seguridad ofensiva, validación de vulnerabilidades y simulación de adversarios en aplicaciones web y perímetros de red.
* [Contención de Fugas de Datos](https://ag.tavardt.com/es/ciberseguridad/fuga-de-datos/): Análisis forense digital urgente, evaluación de compromiso perimetral, aislamiento de vectores y soporte en notificaciones obligatorias según el RGPD.
* [Peritaje Forense y Respuesta a Incidentes](https://ag.tavardt.com/es/ciberseguridad/peritaje-forense-respuesta-incidentes/): Preservación de evidencias, análisis de causa raíz de explotación y documentación técnica de cadena de custodia tras incidentes.
* [Bastionado de Servidores e Infraestructura](https://ag.tavardt.com/es/ciberseguridad/servidor-comprometido/): Optimización de kernel, blindaje SSH, segmentación mediante cortafuegos y aplicación estricta de líneas base zero-trust.
* [Mitigación de Ataques DDoS y Filtrado en Borde](https://ag.tavardt.com/es/ciberseguridad/ataque-ddos/): Mitigación volumétrica en capas 3, 4 y 7 con reglas de limitación de tasa distribuidas en los nodos de borde de Cloudflare en España (Madrid - MAD y Barcelona - BCN).
* [Desinfección de Sitios Hackeados](https://ag.tavardt.com/es/ciberseguridad/sitio-hackeado/): Eliminación de puertas traseras (backdoors), extracción de código malicioso PHP/JS ofuscado, saneamiento de listas negras y validación de integridad.
* [Contención de Ransomware](https://ag.tavardt.com/es/ciberseguridad/ransomware/): Aislamiento inmediato de hosts comprometidos, corte de canales de comando y control (C2) y restauración de copias de seguridad inmutables.
* [Defensa por Engaño y Honeypots](https://ag.tavardt.com/es/ciberseguridad/defensa-por-engano-honeypots/): Despliegue estratégico de señuelos, distribución de credenciales señuelo y triangulación automatizada de atacantes.
* [Protección DMARC Antiphishing](https://ag.tavardt.com/es/ciberseguridad/dmarc-proteccion-antiphishing/): Implementación estricta de políticas SPF, DKIM y DMARC en modo reject para anular la suplantación de identidad y proteger la reputación del dominio.
* [Remediación de Vulnerabilidades Node.js](https://ag.tavardt.com/es/ciberseguridad/correccion-vulnerabilidad-nodejs-servidor/): Auditoría de dependencias estáticas, mitigación de prototype pollution y aislamiento en tiempo de ejecución.
* [Hardening de Servidores PHP](https://ag.tavardt.com/es/ciberseguridad/correccion-vulnerabilidad-php-servidor/): Saneamiento de código heredado, resolución de inyecciones SQL y configuración endurecida de PHP-FPM.
* [Protección de Certificados eMudhra](https://ag.tavardt.com/es/ciberseguridad/compromiso-certificados-emudhra/): Auditoría del ciclo de vida de claves criptográficas, revocación de certificados comprometidos y alineación con entidades certificadoras reconocidas.

### Ingeniería Cloudflare y Seguridad Perimetral
* [Central de Ingeniería Cloudflare](https://ag.tavardt.com/es/cloudflare/): Arquitectura completa en el edge, reducción global de latencia y gobernanza de firewall de aplicaciones web (WAF).
* [Migración DNS sin Downtime y Firewall WAF](https://ag.tavardt.com/es/cloudflare/migracion-dns-waf/): Transición de nameservers con paridad BIND sin pérdida de registros, TLS 1.3 Full (Strict), reglas OWASP y DNSSEC.
* [Optimización de Caché Edge y Tiered Cache](https://ag.tavardt.com/es/cloudflare/optimizacion-cache-edge/): Topología Tiered Cache para cache-hit superior al 85%, Cache Reserve en R2 y TTFB inferior a 150ms.
* [Seguridad Zero Trust y Túneles Cloudflare](https://ag.tavardt.com/es/cloudflare/acceso-zero-trust/): Sustitución de VPNs lentas por Cloudflare Access, túneles cifrados cloudflared, SSO/MFA y postura de dispositivo.
* [Ingeniería Cloudflare Workers y Serverless](https://ag.tavardt.com/es/cloudflare/ingenieria-workers/): Microservicios en Isolates V8 sin cold-start, enrutamiento Geo/ASN, Workers KV, base de datos D1 y Durable Objects.
* [GTM Server-Side en Cloudflare Workers](https://ag.tavardt.com/es/cloudflare/gtm-server-side/): Etiquetado 100% first-party bajo subdominio apex, cookies HTTPOnly inmunes a bloqueadores y Meta CAPI / Google Ads S2S.
* [Escudo Anti-DDoS para WordPress y LiteSpeed](https://ag.tavardt.com/es/cloudflare/wordpress-litespeed-ddos/): Ocultación de IP de origen, bloqueo de xmlrpc.php, defensa contra fuerza bruta en wp-login y mitigación HTTP Flood L7.

### Ingeniería Web y Arquitectura Cloud
* [Desarrollo Web a Medida](https://ag.tavardt.com/es/diseno-web/desarrollo-web/): Aplicaciones web sin sobrecarga, renderizadas de forma estática y computadas en el borde para tiempos de respuesta inferiores a un segundo.
* [Diseño Web Responsivo y Rendimiento Móvil](https://ag.tavardt.com/es/diseno-web/diseno-responsivo/): Interfaces fluidas adaptadas a cualquier viewport táctil, diseñadas para erradicar el desplazamiento visual acumulado y la latencia en móviles.
* [Optimización de Plataformas y Core Web Vitals](https://ag.tavardt.com/es/diseno-web/tecnologias-plataformas/): División de código (code-splitting), extracción de CSS crítico y minificación de recursos para alcanzar puntuaciones superiores a 95 en PageSpeed.
* [Diseño UX y UI Corporativo](https://ag.tavardt.com/es/diseno-web/diseno-ux-ui/): Flujos de navegación orientados a la conversión, contrastes cromáticos accesibles (WCAG 2.1 AA) e ingeniería de microinteracciones.
* [Estrategia de Contenidos y Arquitectura Semántica](https://ag.tavardt.com/es/diseno-web/estrategia-de-contenido/): Taxonomía técnica estructurada, narrativas de autoridad sectorial y arquitectura de contenidos optimizada para marcado schema.
* [Mantenimiento Continuo y Soporte Edge](https://ag.tavardt.com/es/diseno-web/mantenimiento-soporte/): Monitorización de disponibilidad bajo acuerdos de nivel de servicio (SLA), aplicación proactiva de parches de seguridad y telemetría de rendimiento continuo.

### Ingeniería WordPress Corporativa y Blindaje
* [Central de Ingeniería WordPress](https://ag.tavardt.com/es/wordpress/): Arquitectura completa de producción, despliegue orientado a la seguridad y ajuste de alta disponibilidad para plataformas WordPress.
* [Blindaje de Seguridad WordPress y Firewall WAF](https://ag.tavardt.com/es/wordpress/blindaje-seguridad-waf/): Ocultación de IP de origen, desactivación de XML-RPC, reglas OWASP Core Rule Set y protección zero-trust para wp-admin.
* [Desarrollo WordPress a Medida y Gutenberg](https://ag.tavardt.com/es/wordpress/desarrollo-a-medida/): Arquitectura limpia en PHP 8.3+ y bloques nativos Gutenberg sin page builders pesados para Core Web Vitals superiores a 95.
* [Mantenimiento Mensual WordPress y Soporte 24/7](https://ag.tavardt.com/es/wordpress/mantenimiento-mensual-soporte/): Actualizaciones aisladas en staging antes de producción, copias de seguridad diarias cifradas y monitorización con SLA.
* [Migración a Cloud VPS para WordPress](https://ag.tavardt.com/es/wordpress/migracion-cloud-vps/): Migración zero-downtime a instancias Cloud VPS NVMe con Redis Object Cache y continuidad total de DNS y correo corporativo.
* [Optimización de Velocidad WordPress y LiteSpeed](https://ag.tavardt.com/es/wordpress/optimizacion-velocidad-litespeed/): Configuración de OpenLiteSpeed/LiteSpeed Cache + ESI, QUIC/HTTP3, limpieza de base de datos y TTFB inferior a 200ms.
* [Recuperación de Sitios WordPress Hackeados](https://ag.tavardt.com/es/wordpress/recuperacion-sitios-hackeados/): Aislamiento forense inmediato, verificación de hashes SHA-256 del Core/plugins, erradicación de backdoors y limpieza de alertas en Google Search Console.

### Publicidad Digital y Arquitectura de Adquisición
* [Auditoría y Consultoría de Publicidad Digital](https://ag.tavardt.com/es/publicidad-digital/auditoria-consultoria/): Auditoría forense de desperdicio de inversión publicitaria, mecánicas de puja, fugas en embudos y modelos de atribución multitoque.
* [Google Ads de Alta Intención](https://ag.tavardt.com/es/publicidad-digital/google-ads/): Campañas de búsqueda con concordancia exacta, grupos de anuncios monomáticos, filtrado riguroso de palabras clave negativas y páginas de aterrizaje de alta conversión.
* [LinkedIn Ads B2B Demand Generation](https://ag.tavardt.com/es/publicidad-digital/linkedin-ads/): Estrategias de marketing basado en cuentas (ABM), segmentación por comités de decisión empresarial e integración con embudos de cualificación técnica.
* [Publicidad Nativa](https://ag.tavardt.com/es/publicidad-digital/publicidad-nativa/): Inserciones contextuales de alta credibilidad y distribución de publirreportajes técnicos en medios sectoriales de referencia.
* [Campañas de Social Ads Multicanal](https://ag.tavardt.com/es/publicidad-digital/anuncios-sociales/): Gestión de campañas en redes sociales estructuradas para la reducción metódica del coste de adquisición de clientes (CAC).
* [Estrategias de Remarketing Dinámico](https://ag.tavardt.com/es/publicidad-digital/remarketing/): Segmentación de audiencias conforme al RGPD y secuencias de reactivación multidispositivo con mensajes hiperrelevantes.

### Marketing Digital, Búsqueda y Crecimiento
* [SEO Técnico, SEM y Estrategia de Búsqueda](https://ag.tavardt.com/es/marketing-digital/seo-sem-ppc/): Eficiencia de rastreo, control exhaustivo de indexación, optimización de grafos de enlaces internos y posicionamiento para intenciones de compra comercial.
* [Optimización de la Tasa de Conversión (CRO)](https://ag.tavardt.com/es/marketing-digital/cro/): Diagnóstico cuantitativo de embudos, pruebas A/B estructuradas, formularios sin fricción y eliminación de barreras cognitivas de usuario.
* [Consultoría Estratégica Digital](https://ag.tavardt.com/es/marketing-digital/estrategia-digital/): Posicionamiento de mercado, construcción de barreras competitivas técnicas y modelos de adquisición de clientes integrales.
* [Marketing de Contenidos de Autoridad](https://ag.tavardt.com/es/marketing-digital/marketing-de-contenidos/): Informes técnicos especializados, documentación técnica de producto y redacción comercial para la captación B2B.
* [Email Marketing Transaccional y Nurturing](https://ag.tavardt.com/es/marketing-digital/email-marketing/): Secuencias automatizadas guiadas por comportamiento, maduración de oportunidades comerciales y protocolos estrictos de entregabilidad en bandeja de entrada.
* [Posicionamiento Orgánico en Redes Sociales](https://ag.tavardt.com/es/marketing-digital/redes-sociales/): Difusión de liderazgo de opinión corporativo, defensa de reputación de marca y fidelización de audiencias cualificadas.

### Identidad de Marca y Activos Corporativos
* [Ingeniería de Identidad de Marca](https://ag.tavardt.com/es/branding/identidad-de-marca/): Manuales de marca integrales, jerarquías tipográficas, sistemas cromáticos normalizados y directrices de diseño corporativo.
* [Identidad Visual Corporativa](https://ag.tavardt.com/es/branding/identidad-visual-corporativa/): Sistemas de diseño vectorial de alto impacto orientados a transmitir solidez institucional y rigor tecnológico.
* [Diseño de Logotipo e Iconografía](https://ag.tavardt.com/es/branding/diseno-de-logotipo/): Activos vectoriales de precisión matemática optimizados para renderizado retina en cualquier factor de forma o resolución.
* [Naming y Mensajes Estratégicos](https://ag.tavardt.com/es/branding/naming-mensajes-de-marca/): Formulación de propuestas de valor diferenciales, manuales de tono de voz y discursos de posicionamiento ejecutivo.
* [Gestión de Marca a Largo Plazo](https://ag.tavardt.com/es/branding/gestion-de-marca/): Gobernanza de activos, supervisión de coherencia multicanal y auditoría continua del valor de marca (brand equity).
* [Activos de Marca Premium](https://ag.tavardt.com/es/branding/activos-premium-de-marca/): Papelería digital personalizada, presentaciones ejecutivas y materiales preparados para comités de dirección e inversores.

### Super Inteligencia Conversacional y Automatización
* [Automatización de WhatsApp Business](https://ag.tavardt.com/es/super-intelligence/whatsapp/): Envío transaccional vía API oficial, cualificación autónoma de oportunidades comerciales y sincronización bidireccional con CRM.
* [Infraestructura Operativa para Telegram](https://ag.tavardt.com/es/super-intelligence/telegram/): Canales seguros de notificación interna y bots para alertas operativas críticas en tiempo real.
* [Flujos Conversacionales para Instagram DM](https://ag.tavardt.com/es/super-intelligence/instagram-dm/): Recepción estructurada de prospectos, lógica de cualificación y agendamiento directo de reuniones consultivas.

<<<<<<< HEAD
***
=======

---
>>>>>>> 217341f (docs(readme): add Corporate WordPress Engineering services and regional links)

## 3. Herramientas Propietarias de Diagnóstico Técnico

La suite diagnóstica de TAVARDT está disponible públicamente para auditorías de vulnerabilidad, validación técnica y evaluación de rendimiento:

* [Evaluador de Robustez de LLMs y Stress Tester de Guardrails](https://tools.tavardt.com/es/evaluador-robustez-llm/): Fuzzer y simulador de seguridad defensiva para auditar system prompts de LLMs frente a inyecciones de prompt, evasión de roles y filtración de instrucciones. Resilience Score (0-100) + blueprints de mitigación. ([Repositorio GitHub](https://tavardt-espana.github.io/llm-robustness-evaluator-es/))
* [Verificador DMARC y Spoofing de Correo](https://tools.tavardt.com/es/verificador-dmarc-correo/): Valida políticas DMARC, alineación SPF y claves públicas DKIM para evitar la suplantación de dominio y ataques de phishing.
* [Analizador de Cabeceras de Seguridad HTTP](https://tools.tavardt.com/es/analisis-cabeceras-seguridad/): Audita la configuración de cabeceras de seguridad web como CSP, HSTS, X-Frame-Options y Referrer-Policy.
* [Detector de SEO Spam y Sitios Hackeados](https://tools.tavardt.com/es/detector-seo-spam-sitio-hackeado/): Detecta inyecciones de enlaces ocultos, contenido malicioso encubierto (cloaking) y ataques SEO en servidores web.
* [Escáner de Archivos Expuestos y Backups](https://tools.tavardt.com/es/escaneo-archivos-expuestos/): Rastrea la presencia pública involuntaria de ficheros sensibles como .env, directorios .git, volcados de bases de datos y respaldos del sistema.
* [Escáner de Vulnerabilidades CMS](https://tools.tavardt.com/es/escaner-vulnerabilidades-cms/): Identifica vulnerabilidades y CVEs conocidos en instalaciones de CMS, plugins desactualizados y dependencias de servidor.
* [Validador de Consent Mode v2 y RGPD](https://tools.tavardt.com/es/validador-consent-mode-v2-rgpd/): Verifica la correcta señalización de Google Consent Mode v2 y la conformidad con los requerimientos del RGPD y la LOPDGDD.
* [Medidor de Core Web Vitals en Tiempo Real](https://tools.tavardt.com/es/medidor-core-web-vitals/): Evalúa métricas críticas de experiencia de usuario: First Contentful Paint (FCP), Largest Contentful Paint (LCP) y Cumulative Layout Shift (CLS).
* [Prueba de SEO Móvil y Viewport](https://tools.tavardt.com/es/prueba-seo-movil/): Comprueba la adaptabilidad a dispositivos móviles, legibilidad tipográfica y dimensionamiento de elementos táctiles.
* [Analizador SEO de Imágenes y Compresión](https://tools.tavardt.com/es/analizador-seo-imagenes/): Evalúa el uso de formatos modernos (WebP/AVIF), atributos de ancho y alto para prevenir desplazamientos de diseño y textos alternativos.
* [Auditor de Preparación para Búsqueda IA (GEO)](https://tools.tavardt.com/es/auditor-busqueda-ia-geo/): Analiza la capacidad de extracción semántica e idoneidad de citación en motores generativos como ChatGPT, Claude y Perplexity.
* [Validador de Marcado Schema.org JSON-LD](https://tools.tavardt.com/es/validador-schema-markup/): Inspecciona la sintaxis y jerarquía de datos estructurados en formato JSON-LD para asegurar elegibilidad en resultados enriquecidos.
* [Validador de Etiquetas Canónicas](https://tools.tavardt.com/es/validador-etiqueta-canonica/): Audita la coherencia de etiquetas canónicas autorreferenciales y la resolución de contenido duplicado.
* [Validador de Directivas Robots.txt](https://tools.tavardt.com/es/validador-robots-txt/): Verifica sintaxis de rastreo por agente de usuario, exclusiones de ruta y referencias correctas al archivo sitemap.
* [Validador de Sitemap XML](https://tools.tavardt.com/es/validador-sitemap-xml/): Comprueba la codificación, espacios de nombres, códigos de respuesta HTTP y recuento de URLs en índices de sitemaps.
* [Validador de Etiquetas Hreflang Internacionales](https://tools.tavardt.com/es/validador-etiquetas-hreflang/): Comprueba la bidireccionalidad de enlaces hreflang y códigos normalizados según ISO 639-1 e ISO 3166-1.
* [Analizador de Meta Tags y OpenGraph](https://tools.tavardt.com/es/analizador-meta-tags-seo/): Examina etiquetas de título, meta descripciones, protocolos OpenGraph y especificaciones de Twitter Cards.
* [Analizador de Jerarquía de Encabezados (H1-H6)](https://tools.tavardt.com/es/analizador-etiquetas-encabezado/): Valida la coherencia estructural de los niveles de titulación para la accesibilidad web y el indexado de búsqueda.
* [Verificador de Redirecciones HTTP 301](https://tools.tavardt.com/es/verificador-redirecciones-301/): Rastrea cadenas de redirección 301/302, bucles infinitos y degradaciones de protocolo de seguridad.
* [Detector de Enlaces Rotos y Errores 404](https://tools.tavardt.com/es/detector-enlaces-rotos/): Rastrea vínculos internos y salientes para detectar hipervínculos rotos, fallos de resolución DNS y páginas no encontradas.
* [Calculadora de ROI y CAC en Publicidad Digital](https://tools.tavardt.com/es/calculadora-roi-trafico-de-pago/): Modela costes de captación de clientes, retorno del gasto publicitario (ROAS) y valor del ciclo de vida del cliente (LTV).

***

## 4. Gobernanza Técnica y Estándares Operativos

Todas las soluciones de ingeniería y despliegues gestionados en el perímetro de TAVARDT España operan bajo estrictos estándares:
* Bloqueo Estricto de Rastreadores de Terceros: Rechazo por defecto de scripts publicitarios o de telemetría no consentidos expresamente por el usuario.
* Computación en Borde (Edge-First): Enrutamiento directo mediante la red global de Cloudflare con nodos de proximidad en Madrid (MAD) y Barcelona (BCN).
* Rigor de Ciberseguridad: Obligatoriedad de TLS 1.3, Content Security Policy estricta (CSP Nivel 3), inclusión en la lista HSTS Preload y verificación criptográfica DNSSEC.
* Cumplimiento Normativo: Cumplimiento riguroso del RGPD, la LOPDGDD y los esquemas de seguridad aplicables en territorio español y europeo (ENS, guías CCN-CERT e INCIBE).

***

## 5. Contacto y Consultas Institucionales

* Portal Corporativo: [https://ag.tavardt.com/es/](https://ag.tavardt.com/es/)
* Suite de Herramientas Técnicas: [https://tools.tavardt.com/es/](https://tools.tavardt.com/es/)
* Correo Electrónico Institucional: [contact@tavardt.com](mailto:contact@tavardt.com)
* Canal de Atención Directa: [Consulta Técnica Directa con Sofia (WhatsApp)](https://wa.me/5584987721775?text=Hola%20Sofia,%20me%20pongo%20en%20contacto%20a%20trav%C3%A9s%20de%20la%20organizaci%C3%B3n%20GitHub%20de%20TAVARDT%20Espa%C3%B1a%20para%20una%20consulta%20t%C3%A9cnica.)

***

© 2026 TAVARDT. Todos los derechos reservados.
