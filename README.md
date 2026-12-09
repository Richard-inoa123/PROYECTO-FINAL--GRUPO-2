# PROYECTO-FINAL--GRUPO-2
TRABAJO FINAL ONEL 
Diseño, implementación y aseguramiento de la red empresarial multisede de NETWAVE 5 
Equipo de Ingeniería de Redes — Empresa 2 (Grupo Miércoles-2)
Instituto Tecnológico de las Américas (ITLA), Centro de Excelencia de Redes y Seguridad
TI-203 Redes Empresariales (ENSA v7.02) — Proyecto Final
Link camva:  https://canva.link/xwf9v6ndu5ge6s2 
Link github: 
Docente: Onel Luis Pelegrino
Diciembre de 2026
Resumen
El presente informe documenta el diseño, la implementación, el aseguramiento y la verificación de la red empresarial multisede de NETWAVE 5  S.R.L., una empresa dominicana ficticia de ventas y servicios con sede central en Santo Domingo y sucursales en Santiago y La Romana. La solución se construyó en PNETLab sobre un modelo jerárquico con núcleo colapsado en la sede central, direccionamiento IPv4 con VLSM dimensionado para un crecimiento del 40 % a cinco años, redundancia de capa 2 y capa 3 (Rapid PVST+, EtherChannel LACP y HSRP versión 2 con balanceo por VLAN), enrutamiento OSPFv2 multiárea autenticado, túneles GRE protegidos con IPsec entre la sede y cada sucursal, y traducción de direcciones (PAT y NAT estática) en los bordes. La seguridad se abordó en capas, desde el endurecimiento administrativo con SSHv2 y AAA con RADIUS hasta las protecciones de capa 2 y un conjunto de listas de control de acceso nombradas. Se integraron además servicios corporativos sobre Linux (DNS, DHCP, web, correo, NFS, RADIUS, NTP, Syslog, SNMP y TFTP), una política de calidad de servicio para la voz del centro de llamadas, un script de automatización en Python, una propuesta de virtualización del centro de datos y una cotización con ITBIS. El documento cierra con el plan de pruebas, la bitácora de incidencias y un análisis crítico de las decisiones tomadas.
Palabras clave: VLSM, OSPF multiárea, GRE sobre IPsec, HSRP, seguridad de capa 2, ACL, QoS, automatización de redes.
1. Introducción y pilares del diseño de redes empresariales
1.1 Contexto de la organización
NETWAVE 5 S.R.L. (dominio corporativo caribeconecta.com.do) es una empresa dominicana dedicada a la venta de productos y servicios mediante tres canales: un centro de llamadas (call center), la venta por Internet y la venta directa en sus oficinas. La sede central se ubica en Santo Domingo y agrupa a 2000 empleados distribuidos en dos edificios: el Edificio A, que aloja a los departamentos operativos y administrativos, y el Edificio B, donde se encuentra el centro de datos. La sucursal de Santiago cuenta con 1200 empleados y replica la estructura operativa de la sede a menor escala, mientras que la sucursal de La Romana, con 200 empleados, funciona como oficina regional de ventas.
El negocio depende de manera crítica de la red: el centro de llamadas requiere voz sobre IP con baja latencia y fluctuación (jitter) controlada, el portal web debe estar disponible desde Internet y las sucursales necesitan acceso permanente y cifrado a los servidores centrales. Cualquier interrupción se traduce directamente en ventas perdidas y en una degradación de la atención al cliente.
1.2 Problema y pregunta motriz
El proyecto responde a la pregunta motriz planteada por el cliente: ¿cómo diseñar una red empresarial segura, redundante, administrable y preparada para crecer un 40 % en cinco años, que una la sede de Santo Domingo con sus sucursales y sostenga un call center, las ventas por Internet y la venta directa? Para resolverla, el equipo de ingeniería trabajó con la metodología Scrum (Schwaber y Sutherland, 2020) en sprints incrementales, de modo que cada incremento (diseño y capa 2; capa 3 e Internet; WAN segura y servicios; seguridad, operación y cierre) se integró y verificó antes de avanzar al siguiente.
1.3 Objetivos
El objetivo general consiste en diseñar, implementar, asegurar y documentar una red multisede funcional en PNETLab que satisfaga los requerimientos técnicos del curso ENSA v7.02 y las necesidades de negocio de NETWAVE 5 S.R.L.
De manera específica, se busca elaborar un plan de direccionamiento VLSM sin solapamientos, resumible por sede y con capacidad para el crecimiento proyectado; implementar redundancia de capa 2 y capa 3 con conmutación por falla verificable; establecer conectividad entre sedes mediante OSPFv2 multiárea sobre túneles cifrados; aplicar controles de seguridad administrativos, de capa 2 y de filtrado de tráfico coherentes con una matriz de amenazas; desplegar los servicios corporativos y de administración de la red; priorizar la voz del centro de llamadas; y sustentar la propuesta con evidencia técnica, una bitácora de incidencias, una propuesta de virtualización y una cotización realista.
1.4 Pilares del diseño de redes empresariales
Una red empresarial bien diseñada se apoya en un conjunto de pilares que guían cada decisión técnica (Cisco Networking Academy, 2020; Oppenheimer, 2011). La tabla 1 resume cómo se materializó cada pilar en la red de NETWAVE 5.
Tabla 1
Pilares del diseño y su aplicación en NETWAVE 5 S.R.L.
Pilar	Descripción	Implementación en la red
Escalabilidad	Capacidad de crecer sin rediseñar	VLSM con 40 % de crecimiento, bloques sumarizables por sede (/19, /20, /23) y reserva para Puerto Plata y Barahona
Redundancia y disponibilidad	Eliminación de puntos únicos de falla	HSRP v2 con preempt y balanceo por VLAN, EtherChannel LACP, Rapid PVST+ con raíz alineada, doble uplink en el acceso
Seguridad	Protección de la confidencialidad, integridad y disponibilidad	SSHv2, AAA/RADIUS, port security, DHCP Snooping, DAI, BPDU Guard, Root Guard, ACL nombradas e IPsec
Calidad de servicio (QoS)	Tratamiento diferenciado del tráfico sensible	VLAN de voz dedicada, marcado DSCP EF y cola de prioridad estricta (LLQ) en la WAN
Administrabilidad	Operación, monitoreo y recuperación eficientes	VLAN de gestión, NTP, Syslog, SNMP, respaldos en TFTP y automatización con Python
Modularidad	División en bloques funcionales independientes	Modelo jerárquico por sede, áreas OSPF por sucursal y centro de datos separado
Nota. Elaboración propia del equipo de ingeniería.
1.5 Modelo jerárquico y alcance de la implementación
La sede central adopta un modelo jerárquico de dos niveles con núcleo colapsado: los switches multicapa DSW1-HQ y DSW2-HQ concentran las funciones de núcleo y distribución, enrutan entre VLAN y se conectan al router de borde R-HQ, mientras que los switches de acceso ASW1-HQ y ASW2-HQ conectan a los usuarios y el switch SW-DC-HQ conecta a los servidores. Santiago reproduce el mismo esquema con DSW1-STI, DSW2-STI, ASW1-STI y ASW2-STI. En La Romana, dado su tamaño, se optó por un diseño plano de acceso/distribución con dos switches (SW1-ROM y SW2-ROM) y enrutamiento entre VLAN en el router R-ROM mediante router-on-a-stick.
La topología de referencia del enunciado contempla seis switches de acceso y dos de centro de datos en HQ, y cuatro switches de acceso en Santiago. Por limitaciones de recursos del simulador, el equipo de ingeniería implementó switches de acceso representativos (dos de acceso y uno de centro de datos en HQ, y dos de acceso en Santiago), manteniendo intacta la lógica de doble uplink, las políticas de seguridad y los perfiles de puerto. Este cambio no altera el diseño lógico: los switches adicionales se incorporan replicando la plantilla de configuración, y la cotización (sección 4.13) dimensiona la cantidad real de equipos de producción.
2. Arquitectura de la red, direccionamiento VLSM y conectividad multisede
2.1 Topología general
La sede central funciona como concentrador (hub) de la red: aloja los servidores, la salida principal a Internet y los extremos de los túneles GRE sobre IPsec hacia Santiago (Tunnel0) y La Romana (Tunnel1). Cada sucursal mantiene su propia salida local a Internet mediante PAT, de forma que el tráfico hacia Internet no recorre los túneles y el tráfico corporativo entre sedes siempre viaja cifrado. El proveedor de servicios se simula con el router R-ISP, que publica la dirección 8.8.8.8/32 en una interfaz Loopback.
Figura 1
Topología física y lógica de la red multisede en PNETLab
[INSERTAR CAPTURA DE EVIDENCIA AQUÍ: topologia_general_pnetlab]
[INSERTAR CAPTURA DE EVIDENCIA AQUÍ: diagrama_capa2_y_capa3]
Tabla 2
Inventario de equipos por sede
Sede	Equipo	Router ID OSPF	Función
Internet	R-ISP	— (sin OSPF)	ISP simulado, Loopback 8.8.8.8/32, redes WAN públicas
Santo Domingo (HQ)	R-HQ	1.1.1.1	Borde, PAT y NAT estática, hub VPN, ASBR (default-information originate)
Santo Domingo (HQ)	DSW1-HQ	1.1.1.2	Núcleo colapsado, SVI, HSRP activo y raíz STP en VLAN 10, 20, 40, 60, 99 y 999
Santo Domingo (HQ)	DSW2-HQ	1.1.1.3	Núcleo colapsado, SVI, HSRP activo y raíz STP en VLAN 15, 30 y 50
Santo Domingo (HQ)	ASW1-HQ, ASW2-HQ	—	Acceso de usuarios (Edificio A) con doble uplink
Santo Domingo (HQ)	SW-DC-HQ	—	Acceso del centro de datos (Edificio B), VLAN 60
Santo Domingo (HQ)	6 servidores Linux	—	DNS, DHCP, web, correo, NFS/RADIUS y monitoreo/gestión
Santiago	R-STI	2.2.2.1	Borde, PAT, extremo VPN, ABR entre área 0 y área 1
Santiago	DSW1-STI	2.2.2.2	Distribución, SVI, HSRP activo y raíz STP en VLAN 10, 20, 40, 99 y 999, DHCP local
Santiago	DSW2-STI	2.2.2.3	Distribución, SVI, HSRP activo y raíz STP en VLAN 15 y 30, DHCP local
Santiago	ASW1-STI, ASW2-STI	—	Acceso de usuarios con doble uplink
La Romana	R-ROM	3.3.3.1	Borde, PAT, extremo VPN, router-on-a-stick, DHCP local, ABR entre área 0 y área 2
La Romana	SW1-ROM, SW2-ROM	—	Acceso/distribución con enlaces redundantes (Rapid PVST+)
2.2 Criterios de dimensionamiento VLSM
El dimensionamiento se realizó a partir de la cantidad actual de empleados de cada departamento, multiplicada por un factor de 1,4 para incorporar el crecimiento del 40 % a cinco años. Para cada VLAN se seleccionó el menor prefijo que satisface la condición 2^h − 2 ≥ hosts proyectados, donde h es la cantidad de bits de host. Las subredes se asignaron de mayor a menor tamaño dentro de cada bloque de sede para evitar fragmentación y garantizar la alineación en fronteras de bits. Por ejemplo, el Call Center de HQ, con 900 empleados, proyecta 1260 hosts; como 2^10 − 2 = 1022 resulta insuficiente y 2^11 − 2 = 2046 sí lo cubre, se asignó un prefijo /21.
2.3 Normalización del bloque y sumarización por sede
La tabla de direcciones por empresa del curso asignó a la Empresa 2 la red privada 172.13.9.0/16 y la red pública 137.0.0.0/27. Con una máscara /16, la porción de red es 172.13.0.0; la notación 172.13.9.0/16 contiene bits de host encendidos y, por tanto, no representa una dirección de red válida en Cisco IOS ni en Linux. Por ello, el equipo de ingeniería normalizó el bloque a 172.13.0.0/16 y lo distribuyó en bloques contiguos y sumarizables por sede, reservando las subredes de forma ordenada para evitar solapamientos entre sedes y departamentos (tabla 3). Conviene señalar que 172.13.0.0/16 no pertenece al espacio privado definido en el RFC 1918 (172.16.0.0/12; Rekhter et al., 1996); su uso se mantiene por tratarse de la asignación oficial del curso en un laboratorio aislado, y esta limitación se analiza en la sección 6.
Tabla 3
Distribución del bloque 172.13.0.0/16 por sede
Uso	Bloque resumen	Rango	Capacidad	Observación
HQ Santo Domingo	172.13.0.0/19	172.13.0.0 – 172.13.31.255	8192 direcciones	Área 0
Santiago	172.13.32.0/20	172.13.32.0 – 172.13.47.255	4096 direcciones	Resumido en R-STI (ABR del área 1)
La Romana	172.13.48.0/23	172.13.48.0 – 172.13.49.255	512 direcciones	Resumido en R-ROM (ABR del área 2)
Enlaces y túneles	172.13.50.0/24	172.13.50.0 – 172.13.50.255	64 enlaces /30	Enlaces punto a punto internos
Reserva futura	172.13.51.0 – 172.13.255.255	—	—	Puerto Plata, Barahona y expansión
2.4 Plan de direccionamiento VLSM detallado
En HQ y Santiago la puerta de enlace de cada VLAN es la IP virtual (VIP) de HSRP; DSW1 utiliza la segunda dirección utilizable y DSW2 la tercera. Las direcciones .2 a .19 de cada subred de usuarios se excluyen de DHCP para equipos de red, impresoras y asignaciones estáticas. En La Romana la puerta de enlace es la subinterfaz 802.1Q de R-ROM.
Tabla 4
VLSM de la sede central (172.13.0.0/19)
VLAN	Departamento	Empleados hoy	Hosts a 5 años	Subred	Máscara	Gateway (VIP)	Rango utilizable	Broadcast
10	Call Center	900	1260	172.13.0.0/21	255.255.248.0	172.13.0.1	172.13.0.1 – 172.13.7.254	172.13.7.255
15	Voz	900	1260	172.13.8.0/21	255.255.248.0	172.13.8.1	172.13.8.1 – 172.13.15.254	172.13.15.255
20	Ventas	500	700	172.13.16.0/22	255.255.252.0	172.13.16.1	172.13.16.1 – 172.13.19.254	172.13.19.255
30	Administración	300	420	172.13.20.0/23	255.255.254.0	172.13.20.1	172.13.20.1 – 172.13.21.254	172.13.21.255
40	Gerencia y RR. HH.	200	280	172.13.22.0/23	255.255.254.0	172.13.22.1	172.13.22.1 – 172.13.23.254	172.13.23.255
50	TI	100	140	172.13.24.0/24	255.255.255.0	172.13.24.1	172.13.24.1 – 172.13.24.254	172.13.24.255
60	Servidores	6 servidores	30	172.13.25.0/27	255.255.255.224	172.13.25.1	172.13.25.1 – 172.13.25.30	172.13.25.31
99	Gestión	Equipos de red	62	172.13.25.64/26	255.255.255.192	172.13.25.65	172.13.25.65 – 172.13.25.126	172.13.25.127
Nota. En la VLAN 60, DSW1-HQ usa 172.13.25.2 y DSW2-HQ 172.13.25.3. En la VLAN 99, DSW1-HQ usa .66, DSW2-HQ .67, ASW1-HQ .68, ASW2-HQ .69 y SW-DC-HQ .70. Quedan como reserva de la sede los bloques 172.13.25.32/27, 172.13.25.128/25, 172.13.26.0/23 y 172.13.28.0/22.
Tabla 5
VLSM de la sucursal Santiago (172.13.32.0/20)
VLAN	Departamento	Empleados hoy	Hosts a 5 años	Subred	Máscara	Gateway (VIP)	Rango utilizable	Broadcast
10	Call Center	500	700	172.13.32.0/22	255.255.252.0	172.13.32.1	172.13.32.1 – 172.13.35.254	172.13.35.255
15	Voz	500	700	172.13.36.0/22	255.255.252.0	172.13.36.1	172.13.36.1 – 172.13.39.254	172.13.39.255
20	Ventas	400	560	172.13.40.0/22	255.255.252.0	172.13.40.1	172.13.40.1 – 172.13.43.254	172.13.43.255
30	Administración	200	280	172.13.44.0/23	255.255.254.0	172.13.44.1	172.13.44.1 – 172.13.45.254	172.13.45.255
40	TI	100	140	172.13.46.0/24	255.255.255.0	172.13.46.1	172.13.46.1 – 172.13.46.254	172.13.46.255
99	Gestión	Equipos de red	30	172.13.47.0/27	255.255.255.224	172.13.47.1	172.13.47.1 – 172.13.47.30	172.13.47.31
Nota. En la VLAN 99, DSW1-STI usa .2, DSW2-STI .3, ASW1-STI .4 y ASW2-STI .5. Quedan como reserva 172.13.47.32/27, 172.13.47.64/26 y 172.13.47.128/25.
Tabla 6
VLSM de la sucursal La Romana (172.13.48.0/23)
VLAN	Departamento	Empleados hoy	Hosts a 5 años	Subred	Máscara	Gateway (R-ROM)	Rango utilizable	Broadcast
10	Oficina General	120	168	172.13.48.0/24	255.255.255.0	172.13.48.1	172.13.48.1 – 172.13.48.254	172.13.48.255
20	Ventas	60	84	172.13.49.0/25	255.255.255.128	172.13.49.1	172.13.49.1 – 172.13.49.126	172.13.49.127
30	TI	20	28	172.13.49.128/27	255.255.255.224	172.13.49.129	172.13.49.129 – 172.13.49.158	172.13.49.159
99	Gestión	Equipos de red	14	172.13.49.160/28	255.255.255.240	172.13.49.161	172.13.49.161 – 172.13.49.174	172.13.49.175
Nota técnica. El primer borrador de La Romana partía de 172.13.9.0/24 (VLAN 10) y 172.13.10.0/24 (VLAN 20, 30 y 99). Ese rango cae dentro del bloque 172.13.8.0/21 (172.13.8.0 – 172.13.15.255) asignado a la VLAN 15 de Voz en HQ, lo que habría generado rutas solapadas en OSPF y pérdida de conectividad para la telefonía. Por ello, la sucursal se unificó bajo el bloque 172.13.48.0/23, contiguo al de Santiago y resumible en un único prefijo. En la VLAN 99, SW1-ROM usa .162 y SW2-ROM .163. Quedan como reserva 172.13.49.176/28 y 172.13.49.192/26.
Tabla 7
Enlaces internos y túneles (172.13.50.0/24)
Enlace	Subred	Extremo A	Extremo B	Área OSPF
R-HQ – DSW1-HQ	172.13.50.0/30	R-HQ .1	DSW1-HQ .2	0
R-HQ – DSW2-HQ	172.13.50.4/30	R-HQ .5	DSW2-HQ .6	0
R-STI – DSW1-STI	172.13.50.8/30	R-STI .9	DSW1-STI .10	1
R-STI – DSW2-STI	172.13.50.12/30	R-STI .13	DSW2-STI .14	1
Tunnel0 HQ – Santiago	172.13.50.16/30	R-HQ .17	R-STI .18	0
Tunnel1 HQ – La Romana	172.13.50.20/30	R-HQ .21	R-ROM .22	0
Tabla 8
Direccionamiento público de los bordes (137.0.0.0/27)
Enlace	Subred	R-ISP	Router de borde	Observación
HQ – ISP	137.0.0.0/29	137.0.0.1	R-HQ 137.0.0.2	137.0.0.3 reservada para la NAT estática del servidor web
Santiago – ISP	137.0.0.8/30	137.0.0.9	R-STI 137.0.0.10	Fuera de OSPF
La Romana – ISP	137.0.0.12/30	137.0.0.13	R-ROM 137.0.0.14	Fuera de OSPF
Loopback de Internet	8.8.8.8/32	Loopback0	—	Destino de pruebas de salida a Internet
Nota. Quedan libres 137.0.0.16/28 para futuros bordes (Puerto Plata y Barahona) o servicios públicos adicionales.
Tabla 9
Servidores del centro de datos (VLAN 60, gateway 172.13.25.1)
Servidor	Dirección IP	Software	Servicio	Dirección pública
SRV-DNS	172.13.25.10/27	BIND9	DNS autoritativo y recursivo interno	—
SRV-DHCP	172.13.25.11/27	ISC DHCP	DHCP central con relay (ip helper-address)	—
SRV-WEB	172.13.25.12/27	Apache2	Portal corporativo www	137.0.0.3 (NAT estática)
SRV-MAIL	172.13.25.13/27	Postfix y Dovecot	Correo SMTP e IMAP	—
SRV-NFS-RADIUS	172.13.25.14/27	NFS y FreeRADIUS	Almacenamiento compartido y AAA	—
SRV-MGMT	172.13.25.15/27	Chrony, rsyslog, snmpd, tftpd-hpa	NTP, Syslog, SNMP, TFTP y automatización	—
2.5 Diseño de capa 2: VLAN, troncales, EtherChannel y Rapid PVST+
Cada sede cuenta con VLAN por departamento, una VLAN de gestión, la VLAN nativa 999 (sin usuarios ni dirección IP) y la VLAN de estacionamiento 666, a la que se asignan todos los puertos sin uso en estado shutdown. Se evitó la VLAN 1 para cualquier función, con el fin de mitigar ataques de salto de VLAN por doble etiquetado y separar el tráfico de control del tráfico de usuario.
Tabla 10
Catálogo de VLAN por sede
VLAN	Nombre	HQ	Santiago	La Romana
10	CALL_CENTER / OFICINA	Call Center	Call Center	Oficina General
15	VOZ	Voz	Voz	—
20	VENTAS	Ventas	Ventas	Ventas
30	ADMINISTRACION / TI	Administración	Administración	TI
40	RRHH / TI	Gerencia y RR. HH.	TI	—
50	TI	TI	—	—
60	SERVIDORES	Servidores	—	—
99	GESTION	Gestión	Gestión	Gestión
666	ESTACIONAMIENTO	Puertos sin uso	Puertos sin uso	Puertos sin uso
999	NATIVA	Nativa 802.1Q	Nativa 802.1Q	Nativa 802.1Q
Todos los troncales se configuraron de forma estática con encapsulación 802.1Q, VLAN nativa 999, lista explícita de VLAN permitidas y switchport nonegotiate para deshabilitar DTP. La tabla 11 resume las VLAN permitidas por tipo de enlace.
Tabla 11
VLAN permitidas por troncal
Troncal	VLAN permitidas	Justificación
DSW1-HQ ↔ DSW2-HQ (Port-channel 1)	10, 15, 20, 30, 40, 50, 60, 99, 999	Transporta todas las VLAN de la sede para HSRP y STP
DSW-HQ ↔ ASW1-HQ / ASW2-HQ	10, 15, 20, 30, 40, 50, 99, 999	VLAN de usuarios, voz y gestión del Edificio A
DSW-HQ ↔ SW-DC-HQ	60, 99, 999	Solo servidores y gestión en el centro de datos
DSW1-STI ↔ DSW2-STI (Port-channel 1)	10, 15, 20, 30, 40, 99, 999	Todas las VLAN de Santiago
DSW-STI ↔ ASW1-STI / ASW2-STI	10, 15, 20, 30, 40, 99, 999	VLAN de usuarios, voz y gestión
R-ROM ↔ SW1-ROM y SW1-ROM ↔ SW2-ROM	10, 20, 30, 99, 999	VLAN de La Romana y gestión
Entre DSW1 y DSW2 de cada sede se formó un EtherChannel LACP (Port-channel 1) en modo active en ambos extremos, lo que agrega ancho de banda, evita que STP bloquee uno de los enlaces físicos y ofrece tolerancia a la falla de un miembro. Se eligió LACP (IEEE 802.3ad) por ser un estándar abierto que negocia y verifica la coherencia de los miembros, a diferencia del modo on, que no detecta errores de cableado.
El protocolo de árbol de expansión es Rapid PVST+, que converge en segundos y mantiene una instancia por VLAN. El puente raíz de cada VLAN se alineó con el router HSRP activo para que el tráfico de capa 2 llegue a la puerta de enlace por el camino más corto, sin atravesar innecesariamente el Port-channel. La tabla 12 muestra el balanceo resultante.
Tabla 12
Alineación de la raíz STP con el router HSRP activo
Sede	VLAN	Raíz STP primaria / HSRP activo (prioridad 110)	Raíz secundaria / HSRP en espera (prioridad 100)
HQ	10, 20, 40, 60, 99, 999	DSW1-HQ	DSW2-HQ
HQ	15, 30, 50	DSW2-HQ	DSW1-HQ
Santiago	10, 20, 40, 99, 999	DSW1-STI	DSW2-STI
Santiago	15, 30	DSW2-STI	DSW1-STI
La Romana	10, 20, 30, 99, 999	SW1-ROM	SW2-ROM
Nota. La VLAN 999 no tiene SVI ni HSRP; se incluye en la tabla solo por su raíz STP.
El siguiente extracto corresponde a DSW1-HQ; DSW2-HQ invierte las sentencias root primary y root secondary, y los switches de Santiago replican la lógica con sus propias VLAN. Los nombres de interfaz son los de la plantilla de PNETLab y deben contrastarse con show cdp neighbors.
hostname DSW1-HQ
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,40,60,99,999 root primary
spanning-tree vlan 15,30,50 root secondary
!
interface range e0/0 - 1
 description MIEMBRO-PO1-HACIA-DSW2-HQ
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
!
interface Port-channel1
 description ETHERCHANNEL-LACP-DSW1-DSW2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,15,20,30,40,50,60,99,999
 switchport nonegotiate
2.6 Diseño de capa 3: enrutamiento entre VLAN y HSRP versión 2
En HQ y Santiago el enrutamiento entre VLAN se realiza en las SVI de los switches multicapa (ip routing), con HSRP versión 2 para proporcionar una puerta de enlace virtual redundante. Se utilizó la versión 2 porque admite números de grupo hasta 4095, lo que permite que el número de grupo coincida con el identificador de VLAN y facilita la operación. El preempt garantiza que el switch preferido recupere el rol activo tras una falla, y el seguimiento (tracking) del enlace hacia R-HQ reduce la prioridad en 20 si ese enlace cae, de modo que el otro switch asuma el rol activo y no se forme un agujero negro de tráfico. Cada SVI de usuarios incluye ip helper-address hacia el servidor DHCP central. Los enlaces hacia el router de borde se configuraron como puertos enrutados (no switchport).
ip routing
track 1 interface Ethernet0/3 line-protocol
!
interface Ethernet0/3
 description L3-HACIA-R-HQ
 no switchport
 ip address 172.13.50.2 255.255.255.252
!
interface Vlan10
 description CALL_CENTER
 ip address 172.13.0.2 255.255.248.0
 standby version 2
 standby 10 ip 172.13.0.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
 ip helper-address 172.13.25.11
!
interface Vlan15
 description VOZ
 ip address 172.13.8.2 255.255.248.0
 standby version 2
 standby 15 ip 172.13.8.1
 standby 15 priority 100
 standby 15 preempt
 ip helper-address 172.13.25.11
!
interface Vlan60
 description SERVIDORES
 ip address 172.13.25.2 255.255.255.224
 standby version 2
 standby 60 ip 172.13.25.1
 standby 60 priority 110
 standby 60 preempt
 standby 60 track 1 decrement 20
!
interface Vlan99
 description GESTION
 ip address 172.13.25.66 255.255.255.192
 standby version 2
 standby 99 ip 172.13.25.65
 standby 99 priority 110
 standby 99 preempt
En La Romana, R-ROM enruta entre VLAN mediante subinterfaces 802.1Q sobre un único enlace troncal hacia SW1-ROM (router-on-a-stick). La subinterfaz de la VLAN 999 se declara como nativa y no lleva dirección IP. Los switches de acceso de La Romana se administran desde la VLAN 99 con ip default-gateway 172.13.49.161.
hostname R-ROM
interface Ethernet0/1
 description TRONCAL-HACIA-SW1-ROM
 no ip address
 no shutdown
interface Ethernet0/1.10
 description OFICINA
 encapsulation dot1Q 10
 ip address 172.13.48.1 255.255.255.0
interface Ethernet0/1.20
 description VENTAS
 encapsulation dot1Q 20
 ip address 172.13.49.1 255.255.255.128
interface Ethernet0/1.30
 description TI
 encapsulation dot1Q 30
 ip address 172.13.49.129 255.255.255.224
interface Ethernet0/1.99
 description GESTION
 encapsulation dot1Q 99
 ip address 172.13.49.161 255.255.255.240
interface Ethernet0/1.999
 description NATIVA
 encapsulation dot1Q 999 native
2.7 Enrutamiento OSPFv2 multiárea
Se implementó OSPFv2 (Moy, 1998) con un único proceso (OSPF 1) y tres áreas. El área 0 (backbone) abarca el núcleo de HQ y los dos túneles; cada router de sucursal actúa como ABR entre el área 0, a la que accede por su túnel, y el área de su sede. R-HQ es además ASBR, porque inyecta la ruta por defecto hacia Internet con default-information originate.
Tabla 13
Diseño de áreas OSPF
Área	Redes incluidas	Routers	Rol
0 (backbone)	172.13.0.0/19 (SVI de HQ), 172.13.50.0/30, 172.13.50.4/30, túneles 172.13.50.16/30 y 172.13.50.20/30	R-HQ, DSW1-HQ, DSW2-HQ, R-STI (Tunnel0), R-ROM (Tunnel1)	R-HQ: router de backbone y ASBR
1 (Santiago)	172.13.32.0/20, 172.13.50.8/30, 172.13.50.12/30	R-STI, DSW1-STI, DSW2-STI	R-STI: ABR, resume 172.13.32.0/20
2 (La Romana)	172.13.48.0/23	R-ROM	R-ROM: ABR, resume 172.13.48.0/23
Las decisiones de diseño de OSPF se justifican de la siguiente manera. Los enlaces /30 entre routers y switches son Ethernet y, por defecto, OSPF los trataría como redes multiacceso (broadcast), con elección de DR y BDR; como solo existen dos vecinos por segmento, esa elección no aporta valor y retrasa la adyacencia, por lo que se configuró ip ospf network point-to-point. Los túneles GRE ya son punto a punto por naturaleza. Las SVI y subinterfaces de usuarios son segmentos multiacceso, pero se declararon pasivas (passive-interface default) para que sus redes se anuncien sin enviar paquetes Hello hacia los usuarios, lo que elimina adyacencias no autorizadas y, en consecuencia, la necesidad de elegir DR/BDR en ellas. Los Router ID se fijaron manualmente (1.1.1.x, 2.2.2.x y 3.3.3.x) para que sean predecibles y no cambien al modificar interfaces. Se ajustó auto-cost reference-bandwidth a 10000 Mbps para diferenciar enlaces de 1 y 10 Gbps, y se asignó bandwidth 10000 a los túneles para que su costo sea coherente con el enlace WAN contratado. Por último, se habilitó la autenticación MD5 por área con la clave OSPF-KEY, lo que impide que un router no autorizado inyecte rutas.
! ===== R-HQ (ASBR, área 0) =====
router ospf 1
 router-id 1.1.1.1
 auto-cost reference-bandwidth 10000
 area 0 authentication message-digest
 passive-interface default
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/2
 no passive-interface Tunnel0
 no passive-interface Tunnel1
 network 172.13.50.0 0.0.0.3 area 0
 network 172.13.50.4 0.0.0.3 area 0
 network 172.13.50.16 0.0.0.3 area 0
 network 172.13.50.20 0.0.0.3 area 0
 default-information originate
!
interface range Ethernet0/1 - 2
 ip ospf network point-to-point
 ip ospf message-digest-key 1 md5 OSPF-KEY
interface Tunnel0
 ip ospf message-digest-key 1 md5 OSPF-KEY
interface Tunnel1
 ip ospf message-digest-key 1 md5 OSPF-KEY
!
ip route 0.0.0.0 0.0.0.0 137.0.0.1

! ===== DSW1-HQ (área 0) =====
router ospf 1
 router-id 1.1.1.2
 auto-cost reference-bandwidth 10000
 area 0 authentication message-digest
 passive-interface default
 no passive-interface Ethernet0/3
 network 172.13.0.0 0.0.31.255 area 0
 network 172.13.50.0 0.0.0.3 area 0
interface Ethernet0/3
 ip ospf network point-to-point
 ip ospf message-digest-key 1 md5 OSPF-KEY

! ===== R-STI (ABR áreas 0 y 1) =====
router ospf 1
 router-id 2.2.2.1
 auto-cost reference-bandwidth 10000
 area 0 authentication message-digest
 area 1 authentication message-digest
 area 1 range 172.13.32.0 255.255.240.0
 passive-interface default
 no passive-interface Tunnel0
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/2
 network 172.13.50.16 0.0.0.3 area 0
 network 172.13.50.8 0.0.0.3 area 1
 network 172.13.50.12 0.0.0.3 area 1
ip route 0.0.0.0 0.0.0.0 137.0.0.9

! ===== R-ROM (ABR áreas 0 y 2) =====
router ospf 1
 router-id 3.3.3.1
 auto-cost reference-bandwidth 10000
 area 0 authentication message-digest
 area 2 authentication message-digest
 area 2 range 172.13.48.0 255.255.254.0
 passive-interface default
 no passive-interface Tunnel1
 network 172.13.50.20 0.0.0.3 area 0
 network 172.13.48.0 0.0.1.255 area 2
ip route 0.0.0.0 0.0.0.0 137.0.0.13
DSW2-HQ replica la configuración de DSW1-HQ con el Router ID 1.1.1.3 y el enlace 172.13.50.4/30; DSW1-STI y DSW2-STI usan los Router ID 2.2.2.2 y 2.2.2.3, la red 172.13.32.0 0.0.15.255 en el área 1 y sus enlaces /30 respectivos. Las redes públicas de los bordes no se anuncian en OSPF. Cada sucursal mantiene una ruta estática por defecto hacia su ISP (distancia administrativa 1), que prevalece sobre la ruta O*E2 aprendida de R-HQ (distancia 110); así, la navegación de cada sucursal sale por su propio PAT y la ruta de R-HQ queda como referencia de respaldo para el resto de la red. Cabe destacar que en el área 2 R-ROM es el único router, porque la conmutación de La Romana es de capa 2; el área existe para delimitar el dominio de la sucursal y permitir su resumen en un único prefijo.
2.8 Selección de la tecnología WAN
Para la interconexión de sedes se evaluaron tres alternativas. Los costos de la tabla 14 son valores referenciales estimados por el equipo de ingeniería para el mercado dominicano y deben validarse con cotizaciones formales de los proveedores.
Tabla 14
Comparativa de tecnologías WAN
Criterio	MPLS L3VPN	Metro Ethernet	VPN IPsec sobre Internet
Costo mensual referencial por sede (50 Mbps)	RD$ 45 000 – 70 000	RD$ 35 000 – 60 000	RD$ 6 000 – 15 000 (Internet empresarial)
SLA de extremo a extremo	Sí (latencia, pérdida, disponibilidad)	Sí, dentro de la cobertura del proveedor	No; depende del ISP
QoS en el transporte	Sí, clases del proveedor	Parcial	Solo en los bordes propios
Cobertura nacional	Alta en ciudades principales	Limitada fuera de grandes ciudades	Universal
Cifrado	No nativo (red privada del proveedor)	No nativo	Sí, IPsec AES-256
Tiempo de aprovisionamiento	30 a 60 días	30 a 90 días	Días
Soporte de OSPF multicast	Sí	Sí	Sí, mediante GRE
Se eligió VPN sobre Internet con túneles GRE protegidos por IPsec, porque ofrece el menor costo recurrente, cobertura en cualquier localidad, cifrado controlado por la empresa y soporte de multidifusión para OSPF gracias a GRE. Las desventajas (ausencia de SLA de extremo a extremo y de QoS en el transporte) se mitigan con conformación de tráfico y LLQ en los bordes, y se recomienda migrar a una solución SD-WAN con dos proveedores de Internet a mediano plazo (sección 6).
2.9 Túneles GRE sobre IPsec
GRE (Farinacci et al., 2000) encapsula el tráfico entre sedes y permite transportar los Hello multicast de OSPF, mientras que IPsec (Kent y Seo, 2005) aporta confidencialidad, integridad y autenticación del origen. Se utilizó un perfil IPsec aplicado con tunnel protection, que cifra todo el tráfico GRE entre las direcciones públicas de los extremos sin necesidad de un crypto map con ACL de tráfico interesante. El modo transporte evita una cabecera IP adicional, porque GRE ya proporciona la cabecera de túnel.
Tabla 15
Parámetros criptográficos de los túneles
Fase	Parámetro	Valor
IKEv1 / ISAKMP (fase 1)	Cifrado	AES-256
IKEv1 / ISAKMP (fase 1)	Integridad (hash)	SHA-256
IKEv1 / ISAKMP (fase 1)	Autenticación	Clave precompartida por par
IKEv1 / ISAKMP (fase 1)	Grupo Diffie-Hellman	14 (2048 bits)
IKEv1 / ISAKMP (fase 1)	Vida útil	86 400 s
IPsec (fase 2)	Transform-set	ESP-AES-256 con ESP-SHA256-HMAC
IPsec (fase 2)	Modo	Transporte (sobre GRE)
Túnel	MTU / MSS	ip mtu 1400 / ip tcp adjust-mss 1360
! ===== R-HQ (hub) =====
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400
crypto isakmp key <CLAVE-VPN-STI> address 137.0.0.10
crypto isakmp key <CLAVE-VPN-ROM> address 137.0.0.14
!
crypto ipsec transform-set TS-AES256-SHA256 esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile PERFIL-GRE-IPSEC
 set transform-set TS-AES256-SHA256
!
interface Tunnel0
 description GRE-IPSEC-HACIA-R-STI
 bandwidth 10000
 ip address 172.13.50.17 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Ethernet0/0
 tunnel destination 137.0.0.10
 tunnel protection ipsec profile PERFIL-GRE-IPSEC
!
interface Tunnel1
 description GRE-IPSEC-HACIA-R-ROM
 bandwidth 10000
 ip address 172.13.50.21 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Ethernet0/0
 tunnel destination 137.0.0.14
 tunnel protection ipsec profile PERFIL-GRE-IPSEC

! ===== R-STI (spoke); R-ROM es análogo con Tunnel1, .22 y su clave =====
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400
crypto isakmp key <CLAVE-VPN-STI> address 137.0.0.2
crypto ipsec transform-set TS-AES256-SHA256 esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile PERFIL-GRE-IPSEC
 set transform-set TS-AES256-SHA256
interface Tunnel0
 description GRE-IPSEC-HACIA-R-HQ
 bandwidth 10000
 ip address 172.13.50.18 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Ethernet0/0
 tunnel destination 137.0.0.2
 tunnel protection ipsec profile PERFIL-GRE-IPSEC
El ajuste de MTU a 1400 bytes y de MSS a 1360 bytes compensa la sobrecarga de las cabeceras GRE (24 bytes) y ESP (entre 50 y 60 bytes), y evita la fragmentación de las sesiones TCP que atraviesan el túnel. Las direcciones de destino de los túneles se alcanzan por la ruta estática por defecto de cada borde y nunca por OSPF, condición indispensable para evitar el enrutamiento recursivo del túnel.
