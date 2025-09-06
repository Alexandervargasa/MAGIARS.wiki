# 📌 Sección 6: Prueba de concepto 
### 🎯 Objetivo: Validar que el equipo puede instalar, configurar y ejecutar el ambiente de desarrollo con el stack definido (*MERN + PostgreSQL + Flutter + Python para analítica*), logrando un “Hello World” mínimo en cada capa. 



### 🛠️ Tecnologías seleccionadas  
- **Frontend web:** React (parte del stack MERN)
- **Backend:** Node.js con Express.  
- **Base de datos:** PostgreSQL.  
- **Frontend móvil:** Flutter (para futura aplicación móvil).  
- **Ciencia de datos:** Python (para análisis de métricas de conversaciones y reportes).

### ✅ Pruebas realizadas 

#### 1. *Backend (Node.js + Express + PostgreSQL)* 
* Instalación: bash mkdir chatbot-backend && cd chatbot-backend npm init -y npm install express pg 
* Código de prueba (index.js): javascript const express = require("express"); const { Pool } = require("pg"); const app = express(); app.use(express.json()); const pool = new Pool({ user: "postgres", host: "localhost", database: "chatbot_db", password: "admin", port: 5432, }); app.get("/", (req, res) => { res.send("Hello World desde Node.js con Express 🚀"); }); app.get("/db-test", async (req, res) => { const result = await pool.query("SELECT NOW()"); res.json({ server_time: result.rows[0] }); }); app.listen(3000, () => { console.log("Servidor corriendo en http://localhost:3000"); }); 
* Resultado esperado: Al visitar http://localhost:3000/ se obtiene: Hello World desde Node.js con Express 🚀. 
* En /db-test se obtiene la fecha y hora desde PostgreSQL. 

#### 2. *Frontend Web (React)* 
* Creación del proyecto: bash npx create-react-app chatbot-frontend cd chatbot-frontend npm start 
* Código de prueba (App.js): javascript function App() { return (Hello World desde React); } export default App; 
* Resultado esperado: Se muestra un “Hello World” en el navegador.  

#### 3. *Frontend Móvil (Flutter)* 
* Creación del proyecto: bash flutter create chatbot_app cd chatbot_app flutter run 
* Código de prueba (lib/main.dart): dart import 'package:flutter/material.dart'; void main() { runApp(const MyApp()); } class MyApp extends StatelessWidget { const MyApp({super.key}); @override Widget build(BuildContext context) { return MaterialApp( home: Scaffold( appBar: AppBar(title: const Text("Chatbot App")), body: const Center(child: Text("Hello World desde Flutter 📱")), ), ); } } 
* Resultado esperado:* La aplicación móvil muestra el texto “Hello World desde Flutter 📱”.

#### 4. *Ciencia de datos (Python)* 
* Instalación: bash pip install pandas matplotlib psycopg2 
* Script de prueba (analisis.py): python import pandas as pd import matplotlib.pyplot as plt data = {"Usuario": ["A", "B", "C"], "Mensajes": [5, 8, 3]} df = pd.DataFrame(data) print("Hello World desde Python 🐍\n") print(df) df.plot(kind="bar", x="Usuario", y="Mensajes", title="Mensajes por usuario") plt.show() 
* Resultado esperado: Consola imprime el DataFrame con los mensajes. 
* Se genera un gráfico de barras con los usuarios y su número de mensajes. 

### 📊 Evaluación de sostenibilidad * 
- **Rendimiento:** Cada módulo funciona de manera independiente y puede escalar.  
- **Eficiencia:** PostgreSQL asegura consultas rápidas; MERN permite desarrollo ágil. 
- **Escalabilidad:** Arquitectura desacoplada (frontend, backend, móvil, analítica). 
- **Cuidado ambiental:** Uso de contenedores y servicios escalables evita consumo excesivo de recursos en pruebas. 

### 📌 Conclusión 
La prueba de concepto demostró que: 
1. Se levantó correctamente un *backend en Node.js con PostgreSQL*. 
2. Se generaron interfaces básicas con *React y Flutter*. 
3. Se probó el módulo de *ciencia de datos en Python*. 
4. El stack definido es viable y listo para construir las siguientes iteraciones del chatbot.
***
