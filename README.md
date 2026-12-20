# 🏢 Windows Server 2016 Enterprise Lab

<div align="center">

![Nivel](https://img.shields.io/badge/Nivel-Avanzado%20%2F%20Profesional-red?style=for-the-badge)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows%20Server%202016-blue?style=for-the-badge&logo=windows)
![Enfoque](https://img.shields.io/badge/Enfoque-Defense--in--Depth-green?style=for-the-badge&logo=shield)
![Estado](https://img.shields.io/badge/Estado-En%20Desarrollo-yellow?style=for-the-badge)
![Licencia](https://img.shields.io/badge/Licencia-Educativa-purple?style=for-the-badge)

**Laboratorio de infraestructura empresarial basado en Windows Server 2016, orientado al diseño, implementación, administración y protección de servicios corporativos de TI.**

[📋 Tabla de Contenidos](#-tabla-de-contenidos) • [🏗️ Arquitectura](#-arquitectura-de-infraestructura) • [🛠️ Tecnologías](#️-tecnologías-y-herramientas) • [📈 Roadmap](#-roadmap-de-implementación)

</div>

---

## 📋 Tabla de Contenidos

- [🎯 Objetivos del Proyecto](#-objetivos-del-proyecto)
- [🏗️ Arquitectura de Infraestructura](#-arquitectura-de-infraestructura)
- [🛠️ Tecnologías y Herramientas](#️-tecnologías-y-herramientas)
- [🔐 Seguridad e Infraestructura](#-seguridad-e-infraestructura)
- [📈 Roadmap de Implementación](#-roadmap-de-implementación)
- [📂 Estructura del Repositorio](#-estructura-del-repositorio)
- [💼 Competencias Técnicas](#-competencias-técnicas)
- [📚 Documentación y Evidencias](#-documentación-y-evidencias)
- [👨‍💻 Autor](#-autor)

---

## 🎯 Objetivos del Proyecto

El proyecto tiene como objetivo construir un **entorno empresarial virtualizado** que integre servicios de directorio, infraestructura de red, gestión de identidades, seguridad perimetral, administración de endpoints y monitorización de eventos, aplicando un enfoque de **Defense in Depth**.

| 🎯 | Objetivo |
|:---:|:---|
| 🏛️ | Diseñar e implementar una infraestructura de red empresarial. |
| 👥 | Administrar usuarios, grupos, equipos y políticas mediante **Active Directory**. |
| 🌐 | Configurar servicios esenciales de infraestructura de red (DNS, DHCP). |
| 🔑 | Implementar mecanismos de autenticación y gestión de certificados digitales (**PKI**). |
| 🛡️ | Aplicar políticas de seguridad y **hardening** en servidores y estaciones de trabajo. |
| 📊 | Centralizar registros de eventos y auditorías de seguridad (**SIEM**). |
| 📝 | Documentar configuraciones, procedimientos y evidencias técnicas. |

---

## 🏗️ Arquitectura de Infraestructura

El laboratorio contempla una arquitectura **segmentada en diferentes zonas** para representar un entorno corporativo real, aplicando el principio de **Defensa en Profundidad**.

┌─────────────────────────────────────────────────────────────────────────┐
│                            🌐 INTERNET                                  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                    ┌────────────────▼────────────────┐
                    │   🔥 FIREWALL PERIMETRAL        │
                    │        (pfSense)                │
                    │   NAT / IDS / Segmentación      │
                    └────────────────┬────────────────┘
                                     │
              ┌──────────────────────┴──────────────────────┐
              │                                             │
   ┌──────────▼──────────┐                    ┌─────────────▼─────────────┐
   │     🛡️ DMZ          │                    │      🏢 LAN INTERNA       │
   │                     │                    │                           │
   │  ┌───────────────┐  │                    │  ┌─────────────────────┐  │
   │  │  Proxy / WAP  │  │                    │  │   🖥️ Windows Server │  │
   │  │  (Filtrado)   │  │                    │  │      2016 Core      │  │
   │  └───────────────┘  │                    │  ├─────────────────────┤  │
   │                     │                    │  │  AD DS │ DNS │ DHCP │  │
   └─────────────────────┘                    │  │  AD CS │ RRAS│ NPS  │  │
                                              │  └─────────────────────┘  │
                                              │  ┌─────────────────────┐  │
                                              │  │  WSUS │ WDS │ File  │  │
                                              │  └─────────────────────┘  │
                                              │  ┌─────────────────────┐  │
                                              │  │ 💻 Windows 10 (xN)  │  │
                                              │  │   GPO / Hardening   │  │
                                              │  └─────────────────────┘  │
                                              │  ┌─────────────────────┐  │
                                              │  │ 📡 SIEM / Wazuh     │  │
                                              │  │  Monitorización SOC │  │
                                              │  └─────────────────────┘  │
                                              └───────────────────────────┘


> ℹ️ **Nota**: La arquitectura representa el diseño objetivo del laboratorio. Los componentes se documentarán conforme avance su implementación.

---

## 🛠️ Tecnologías y Herramientas

| Categoría | Tecnologías |
|:---|:---|
| 🖥️ **Sistemas Operativos** | Windows Server 2016, Windows 10, Linux (servicios auxiliares) |
| 💿 **Virtualización** | VMware Workstation / VirtualBox |
| 📁 **Directorio e Identidad** | Active Directory Domain Services (AD DS) |
| 🌐 **Resolución de Nombres** | DNS (Domain Name System) |
| 🔢 **Asignación de IPs** | DHCP (Dynamic Host Configuration Protocol) |
| ⚙️ **Administración Centralizada** | Group Policy Objects (GPO) |
| 📜 **Certificados Digitales** | Active Directory Certificate Services (AD CS) |
| 🌍 **Acceso Remoto** | Routing and Remote Access (RRAS) |
| 🔒 **Seguridad de Red** | Windows Firewall, pfSense |
| 🔄 **Gestión de Actualizaciones** | Windows Server Update Services (WSUS) |
| 📦 **Despliegue de Sistemas** | Windows Deployment Services (WDS) |
| 📊 **Monitorización** | Event Viewer, Wazuh / Elastic Security |
| ⚡ **Automatización** | PowerShell |

---

## 🔐 Seguridad e Infraestructura

### 🏛️ Active Directory e Identidad
- ✅ Implementación de un dominio empresarial.
- ✅ Administración centralizada de usuarios y grupos.
- ✅ Organización de unidades organizativas (OU).
- ✅ Aplicación de políticas de grupo (GPO).
- ✅ Delegación de permisos administrativos.

### 🛡️ Seguridad y Hardening
- ✅ Configuración de **Windows Defender** y **Windows Firewall**.
- ✅ Aplicación de políticas de contraseñas robustas.
- ✅ Restricción de privilegios administrativos (Principio de menor privilegio).
- ✅ Auditoría de eventos de seguridad.
- ✅ Protección de estaciones de trabajo mediante GPO.

### 🌐 Infraestructura de Red
- ✅ Configuración de **DNS** y **DHCP**.
- ✅ Segmentación de red mediante firewall.
- ✅ Diseño de una zona desmilitarizada (**DMZ**).
- ✅ Configuración de servicios de acceso remoto (**VPN**).

### 📜 Gestión de Certificados (PKI)
- ✅ Implementación de una infraestructura PKI mediante **AD CS**.
- ✅ Emisión y administración de certificados digitales.
- ✅ Gestión del ciclo de vida de certificados.
- ✅ Exploración de autenticación basada en certificados.

### 📡 Monitorización y Blue Team
- ✅ Recolección centralizada de registros de eventos.
- ✅ Monitorización de actividad de servidores y endpoints.
- ✅ Integración con **Wazuh** o **Elastic Security**.
- ✅ Identificación de eventos sospechosos.
- ✅ Análisis básico de incidentes de seguridad.

---

## 📈 Roadmap de Implementación

### 🟢 Fase 1: Infraestructura Base
- [x] Instalación y configuración de Windows Server 2016.
- [x] Implementación de Active Directory Domain Services.
- [x] Configuración de DNS y DHCP.
- [x] Creación de usuarios, grupos y unidades organizativas.

### 🟡 Fase 2: Seguridad y Políticas
- [x] Implementación de políticas GPO y hardening.
- [ ] Configuración de Active Directory Certificate Services (PKI).
- [ ] Implementación de VPN mediante RRAS.
- [ ] Configuración de firewall y segmentación de red.

### 🔴 Fase 3: Servicios Avanzados
- [ ] Implementación de WSUS.
- [ ] Configuración de WDS.
- [ ] Integración de monitorización mediante Wazuh.
- [ ] Automatización de tareas administrativas con PowerShell.

### 🔵 Fase 4: Documentación y Optimización
- [ ] Documentación de pruebas y evidencias.
- [ ] Evaluación de alta disponibilidad mediante un segundo controlador de dominio.

---

## 📂 Estructura del Repositorio
windows-server-enterprise-lab/
├── 📄 README.md                            # Documentación principal
├── 📁 Documentation/
│   └── 📕 Informe_Server_Windows_2016.pdf  # Informe técnico completo
├── 📁 Architecture/
│   ├── 🖼️ Network-Diagram.png              # Diagrama de red
│   └── 🖼️ Infrastructure-Design.png        # Diseño de infraestructura
├── 📁 Screenshots/
│   ├── 📂 Active-Directory/                # Capturas de AD DS
│   ├── 📂 DNS-DHCP/                        # Capturas de servicios de red
│   ├── 📂 Group-Policy/                    # Capturas de GPOs
│   ├── 📂 Security/                        # Capturas de seguridad
│   └── 📂 Monitoring/                      # Capturas de SIEM
├── 📁 PowerShell/
│   ├── 📂 User-Management/                 # Scripts de gestión de usuarios
│   └── 📂 Administration/                  # Scripts administrativos
├── 📁 GPO-Exports/
│   └── 📂 Security/                        # Backups de GPOs de seguridad
└── 📁 Audit-Reports/                       # Informes de auditoría

---

## 💼 Competencias Técnicas

Este proyecto permite desarrollar y demostrar conocimientos relacionados con:

| Área | Descripción |
|:---|:---|
| 🖥️ **Windows Server Administration** | Instalación, configuración y administración de servicios empresariales. |
| 👥 **Identity and Access Management (IAM)** | Administración de identidades, permisos y autenticación. |
| 🌐 **Network Administration** | Configuración de servicios de red y segmentación de infraestructura. |
| 🔒 **Infrastructure Security** | Hardening, políticas de seguridad y control de acceso. |
| 📜 **PKI & Cryptography** | Gestión de certificados digitales. |
| 🛡️ **Blue Team Operations** | Monitorización, auditoría y análisis de eventos. |
| ⚡ **PowerShell Automation** | Automatización de tareas administrativas. |
| 📝 **Technical Documentation** | Elaboración de diagramas, procedimientos y evidencias técnicas. |

---

## 📚 Documentación y Evidencias

La documentación del proyecto incluirá:

- 📋 **Procedimientos** de instalación y configuración.
- 🗺️ **Diagramas** de arquitectura y topología de red.
- 📸 **Capturas de pantalla** de las implementaciones.
- ⚙️ **Configuraciones relevantes** de los servicios.
- ✅ **Resultados de pruebas** funcionales.
- 🔍 **Evidencias de auditoría** y seguridad.

---

## 👨‍💻 Autor

<div align="center">

### **CyberZenithAI (Joaquín)**

**Enfoque profesional:**

🖥️ Administración de sistemas Windows  
🌐 Infraestructura y redes empresariales  
🛡️ Ciberseguridad defensiva (Blue Team)  
👥 Gestión de identidades y accesos  
⚡ Automatización mediante PowerShell

</div>

---

## ⚠️ Aviso

> 🔔 **Importante**: Este proyecto tiene **fines educativos y de desarrollo profesional**. Todas las implementaciones y pruebas se realizan en un entorno de laboratorio controlado y virtualizado.
>
> Las configuraciones descritas representan **objetivos de implementación** y no necesariamente funcionalidades ya desplegadas. Se documentará el estado real de cada componente conforme avance el proyecto.

---

<div align="center">

### 🏢 Windows Server 2016 Enterprise Lab
**IT Infrastructure & Defensive Security**

*Construyendo infraestructura corporativa segura, una política a la vez.*

</div>
