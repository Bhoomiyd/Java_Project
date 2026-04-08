# Java_Project
Real-time Collaborative Whiteboard - using Java 
Project Overview

The Java Real-Time Collaborative Whiteboard is a web-based application that allows multiple users to draw, write, and interact on a shared canvas simultaneously. It enables real-time communication using WebSockets, making collaboration seamless and instant.
----
 * Features
 Real-time drawing and sketching
 Multi-user collaboration
 Live updates across all connected users
 Color selection and brush customization
 Clear board functionality
 Web-based access (no installation required for users)
----
 * Technologies Used
Backend: Java Spring Boot
Frontend: HTML, CSS, JavaScript
Protocol: WebSocket (STOMP)
Build Tool: Maven / Gradle
Server: Embedded Tomcat (Spring Boot)
----
  * How It Works
Users open the whiteboard in a browser.
A WebSocket connection is established with the server.
When a user draws on the canvas:
Data (coordinates, color, stroke) is sent to the server.
Server broadcasts it to all connected users.
All users see updates in real-time.
