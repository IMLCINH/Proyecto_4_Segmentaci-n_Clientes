# 🛍️ Proyecto 4 - Segmentación de Clientes

## 📋 ¿Qué hace este proyecto?

Agrupa a los clientes de una tienda en 3 tipos según cuánto gastan y cuántas veces vienen al mes. Como lo que hace Amazon o Zara para saber a quién darle ofertas VIP.

## 📊 Datos

- **200 clientes**
- Variables: gasto mensual (€), visitas al mes

## 🤖 Modelo

Usé **K-Means con 3 grupos (clusters)**.
Este modelo no predice nada, AGRUPA. Nadie le dice los grupos, él los descubre solo. Eso se llama Aprendizaje No Supervisado.

## 📈 Resultados - Los 3 tipos de clientes

- **Grupo 0 - Clientes normales:** Gastan poco y vienen poco (1-2 veces al mes)
- **Grupo 1 - Clientes medios:** Gastan medio y vienen 3-5 veces al mes
- **Grupo 2 - Clientes VIP:** Gastan mucho (400-800€) y vienen 6-11 veces al mes

## 💡 Ejemplo real

Un cliente que gasta **500€ y viene 9 veces**...

### **Es del grupo VIP**

## 🛠️ Herramientas

- Python
- Pandas
- Scikit-learn (KMeans)
- Matplotlib
- Google Colab

## ✅ Conclusión

Con este gráfico una tienda sabe a quién tiene que cuidar más: a los VIP. A los normales les puede mandar ofertas para que vengan más.

<img width="935" height="605" alt="proyecto4_segmentacion_animado" src="https://github.com/user-attachments/assets/25d1d0bc-2a99-450a-aced-52c7c4100fbd" />

---
Autor: Iván Martín - Científico de Datos
