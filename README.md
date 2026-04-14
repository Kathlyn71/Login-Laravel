# Login-Laravel
# 📌 Laboratorio #2 – Implementación Login en Laravel

## 🧾 Introducción

El objetivo del laboratorio es implementar un login y registro utilizando Laravel. Además, se busca comprender la arquitectura Modelo-Vista-Controlador (MVC) y la importancia de documentar el proceso de desarrollo.

Patrón MVC:

* **Modelo (Model):** Maneja la lógica de la base de datos.
* **Vista (View):** Representa la interfaz que ve el usuario.
* **Controlador (Controller):** Gestiona la lógica de la aplicación y conecta modelo y vista.

---

## ⚙️ Requisitos Previos

Para la ejecución del laboratorio se utilizaron las siguientes herramientas:

* PHP 8.3.28
* Composer
* Laravel - versión 13
* WampServer
* MySQL
* Visual Studio Code
* Node.js (npm)
* Sistema Operativo: Windows
* 
* **Nota:** Antes de iniciar el laboratorio ya se contaba con la instalación previa de WampServer y Composer, por lo que no fue necesario realizar nuevamente dichos procesos.

---

## 🚀 Instalación y Configuración

### 🧩 1. Instalar Laravel Installer

* **composer global require laravel/installer**
  Instala globalmente el instalador de Laravel en el sistema mediante Composer, permitiendo crear nuevos proyectos Laravel con el comando `laravel new`.

  <img src="img1.png" width="500">

---

### 🧩 2. Crear proyecto Laravel

* **laravel new aaLarav**
  Crea un nuevo proyecto de Laravel llamado "aaLarav" utilizando el instalador previamente configurado. Este comando genera toda la estructura base del framework.

---

### 🧩 3. Ejecutar servidor

* **php artisan serve**
  Inicia el servidor de desarrollo local de Laravel, permitiendo ejecutar la aplicación y acceder a ella desde el navegador mediante la dirección http://127.0.0.1:8000.

  <img src="img2.png" width="500">
---

## 🔐 Instalación del sistema de autenticación

Durante el laboratorio, la profesora presentó la autenticación en Laravel:
**Laravel UI:**

 <img src="img4.png" width="500">

Pero yo utilice Laravel Breeze para implementar el sistema de login y registro.

> **¿Por qué se utilizó Laravel Breeze?**
> Se eligió Laravel Breeze porque es una herramienta oficial, ligera y moderna que facilita la implementación de autenticación en Laravel. Permite generar rápidamente las vistas de login, registro y gestión de usuarios utilizando Blade y Tailwind CSS, sin necesidad de configuraciones complejas. Además, es compatible con las versiones actuales de Laravel, a diferencia de otras opciones más antiguas.

```bash
composer require laravel/breeze --dev
php artisan breeze:install
```
 <img src="img5.png" width="500">

Luego se instalaron las dependencias del frontend:

```bash
npm install
npm run dev
```
---

## 🗄️ Base de Datos

Se configuró MySQL en el archivo `.env`:
<img src="img3.png" width="500">

Se ejecutaron las migraciones para crear las tablas:

```bash
php artisan migrate
```

Esto generó tablas como:

<img src="img6.png" width="500">

---


## 📸 Resultados

El sistema permite:

* Registro de usuarios
* Inicio de sesión
<img src="img7.png" width="500">
  
* Acceso a dashboard
  <img src="img8.png" width="500">

---

## ⚠️ Dificultades y Soluciones

Durante el desarrollo del laboratorio se presentaron los siguientes problemas:

* ❌ **Error: npm no reconocido**
  ✔️ Solución: Se instaló Node.js correctamente.

* ❌ **Conflictos con versiones de PHP**
  ✔️ Solución: Se configuró correctamente el PATH para usar PHP 8.3.

* ❌ **Errores en migraciones**
  ✔️ Solución: se modificó el archivo: app/Providers/AppServiceProvider.php

---

## 📚 Referencias

* https://www.youtube.com/watch?v=GZMGyYNq3hE
* https://virtual.utp.ac.pa/moodle/pluginfile.php/4891515/mod_resource/content/1/Gu%C3%ADa%20del%20Laboratorio%20de%20Login%20de%20Laravel.pdf
* Ppt suministrada "Errores tipicos en la instalción"
* https://laravel.com/docs/13.x/installation
* https://www.youtube.com/watch?v=yp04wvbAJPs

---

## 📅 Fecha de Ejecución

12 de abril 2026

---

## 👤 Información del Estudiante


* Nombre: Kathlyn Morales
* Correo: Kathlyn.Morales@utp.ac.pa
* Curso: Desarrollo de Software VII
* Instructor del Laboratorio: Irina Fong. 

---
