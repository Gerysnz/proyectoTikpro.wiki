# 📚 Documentación de la Base de Datos

## 📌 Descripción General

Esta base de datos está diseñada para una plataforma donde los usuarios pueden:

Crear y publicar proyectos

Clasificar proyectos por categorías

Dar “like” a proyectos

Enviar mensajes entre usuarios

El modelo sigue un enfoque relacional, con claves primarias (pk) y foráneas (fk) para garantizar la integridad de los datos.

## 👤 Tabla users

Almacena la información de los usuarios registrados en la plataforma.

### Campos

* user_id (pk): identificador único del usuario

* user_name: nombre del usuario

* user_surname: apellido del usuario

* description: descripción o biografía

* email: correo electrónico

* password: contraseña (debe almacenarse cifrada)

* phone_number: número de teléfono

* center_company: indica si pertenece a un centro o empresa

* entity_name: nombre de la entidad (si aplica)

### Relaciones

Un usuario puede:

* Crear varios proyectos (users → project)

* Enviar y recibir mensajes

* Dar like a varios proyectos

## 📁 Tabla project

Contiene la información de los proyectos creados por los usuarios.

### Campos

* project_id (pk): identificador único del proyecto

* user_id (fk): usuario creador del proyecto

* title: título del proyecto

* description: descripción del proyecto

* image_path: ruta de la imagen

* video_path: ruta del video

### Relaciones

Cada proyecto pertenece a un único usuario

Un proyecto puede tener:

* Múltiples categorías

* Múltiples likes

👉 Relación añadida (importante):
project.user_id → users.user_id

## ❤️ Tabla likes

Tabla intermedia que representa los “likes” de los usuarios a los proyectos.

### Campos

* user_id (fk): usuario que da el like

* project_id (fk): proyecto que recibe el like

### Características

* Relación muchos a muchos entre usuarios y proyectos

* Un usuario puede dar like a varios proyectos

* Un proyecto puede recibir likes de varios usuarios

## 💬 Tabla message

Almacena los mensajes privados entre usuarios.

### Campos

* message_id (pk): identificador único del mensaje

* remitent_id (fk): usuario que envía el mensaje

* destination_id (fk): usuario que recibe el mensaje

* content: contenido del mensaje

* created_at: fecha y hora de creación

### Relaciones

* Un usuario puede enviar y recibir múltiples mensajes

## 🗂️ Tabla categories

Define las categorías disponibles para clasificar los proyectos.

### Campos

* category_id (pk): identificador único de la categoría

* name: nombre de la categoría

* parent_id (fk): referencia a otra categoría (para jerarquía)

### Características

* Permite categorías y subcategorías

* Relación recursiva (una categoría puede tener una categoría padre)

## 🔗 Tabla project_category

Tabla intermedia para la relación muchos a muchos entre proyectos y categorías.

### Campos

* project_id (pk, fk): proyecto asociado

* category_id (pk, fk): categoría asociada

### Características

* Un proyecto puede pertenecer a varias categorías

* Una categoría puede tener varios proyectos

## 📊 Resumen de Relaciones

* users 1 ── N project

* users N ── N project (mediante likes)

* users 1 ── N message (como remitente y destinatario)

* project N ── N categories (mediante project_category)

* categories 1 ── N categories (jerarquía)
<img width="1160" height="747" alt="image" src="https://github.com/user-attachments/assets/625c7a84-4262-46ec-abe0-ba3f8e150193" />