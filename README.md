# 🏥 Patient Management - Zustand App

Una aplicación profesional para la gestión de pacientes en clínicas o veterinarias, diseñada para llevar un control estricto de citas, síntomas y propietarios, utilizando **Zustand** como motor de estado global.


## ⚡ ¿Por qué Zustand?

Este proyecto implementa **Zustand** para la gestión del estado, lo que permite:
- **Menos Boilerplate:** Un código mucho más limpio y directo que con Redux o Context API.
- **Performance:** Actualizaciones de estado más rápidas y sin re-renders innecesarios.
- **Escalabilidad:** Una estructura de tienda (store) centralizada que facilita el mantenimiento.

## ✨ Funcionalidades

- **Registro de Pacientes:** Formulario completo con validación de campos.
- **CRUD Completo:** 
  - **Create:** Añadir nuevos pacientes.
  - **Read:** Visualizar la lista de pacientes registrados.
  - **Update:** Editar información de citas existentes.
  - **Delete:** Eliminar registros con confirmación.
- **Notificaciones Dinámicas:** Feedback visual al usuario mediante **React Toastify**.
- **Persistencia en LocalStorage:** Gracias al middleware de persistencia de Zustand, los datos no se borran al cerrar el navegador.
- **Diseño Responsivo:** Interfaz moderna construida con Tailwind CSS.

## 🛠️ Stack Tecnológico

- **React.js**: Biblioteca principal.
- **TypeScript**: Tipado estático para evitar errores en la estructura de los pacientes.
- **Zustand**: Gestión de estado global ligera y eficiente.
- **Tailwind CSS**: Estilizado rápido y consistente.
- **React Hook Form**: Para el manejo y validación eficiente de formularios.

## 🚀 Instalación

1. **Clona el repositorio:**
   ```bash
   git clone [https://github.com/rjracer007/pacientes-zustand-app.git](https://github.com/rjracer007/pacientes-zustand-app.git)
