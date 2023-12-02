Expliqer l'hébergement de votre application. (Comment est-ce hébergé, quelles configuration, comment le mettre en place, ...)

## Hosting choice

For the PocketBot project, potential hosting services like Google Cloud, AWS, or Azure could be good. These platforms offer the flexibility for manual installation on virtual machines and boast reasonable pricing structures based on data traffic.

However, taking into account the client's enthusiast status, our initial approach veers towards a more streamlined path. Instead of the conventional cloud services, the deployment strategy revolves around leveraging a Raspberry Pi. While this choice might hinder scalability, it proves cost-effective and adaptable for refining the application in real-world scenarios.

Looking ahead, any of the three major cloud providers – Google Cloud, AWS, and Azure – remain strong contenders for future deployment. These services furnish essential safety features and backup functionalities, albeit obtaining precise pricing information might pose a challenge.

## Configuration
### requirements
    Operating System:
        Utilize a Raspberry Pi-compatible operating system, preferably Raspberry Pi OS (formerly Raspbian). Ensure your Raspberry Pi is running the latest version of the operating system to benefit from security updates and compatibility improvements.

    Web Server (Apache2):
        Install Apache2, a widely-used web server, to host the PocketBot application. Check for the latest version and compatibility with your Raspberry Pi OS. Apache2 will handle incoming HTTP requests and serve the PocketBot interface.

    SSL Certificate Management (Certbot):
        Employ Certbot, a tool for managing SSL certificates, to secure communication between users and the PocketBot application. Install Certbot and ensure it's compatible with the version of Apache2 installed.

- Database Management System (MariaDB):
        Choose MariaDB as the database management system for PocketBot. Install the appropriate version compatible with your Raspberry Pi OS. MariaDB will store and manage the application's data.

- PocketBot Application:
Download or clone the PocketBot application from the official repository. Ensure your Raspberry Pi meets any language or framework requirements specified by the application.

### installation 
1. Install Apache2:
    Installing Apache2 is essential to serve as the web server for PocketBot. Apache2, a widely-used and robust web server, will handle HTTP requests and serve the PocketBot application.

2. Configure Apache Virtual Host:
    Create a new virtual host configuration file for PocketBot. This step involves specifying settings such as DocumentRoot, ServerName, and any other specific configurations needed for the proper functioning of the application.

3. Enable the Site:
    After configuring the virtual host, it needs to be enabled to instruct Apache to serve the PocketBot application. The a2ensite command is used to enable the virtual host.

4. Install Certbot for SSL:
    The installation of Certbot is crucial to secure the communication between users and the PocketBot application. Certbot is used to obtain SSL/TLS certificates from Let's Encrypt, ensuring encrypted data transfer.

5. Obtain SSL Certificate:
    Run Certbot to obtain an SSL certificate for your PocketBot domain. This step involves validating ownership of the domain and setting up the necessary SSL configurations in Apache.

6. Restart Apache:
    After making changes to the Apache configuration and obtaining the SSL certificate, it's important to restart the Apache service to apply the new settings.

### Database Setup using MariaDB:

1. Install MariaDB:
    MariaDB is chosen as the database management system for PocketBot due to its reliability and performance. Installing MariaDB provides the infrastructure for storing and retrieving data.

2. Secure MariaDB Installation:
    Securing the MariaDB installation involves setting a root password and implementing additional security measures to protect the database from unauthorized access.

3.  Create Database and User:
    Creating a dedicated database and user for PocketBot is necessary. This step involves defining a database to store PocketBot data and a user with specific privileges for accessing and managing that database.

4.  Configure PocketBot with MariaDB:
    The PocketBot application needs to be configured to use the MariaDB database. This involves updating the PocketBot configuration with the database name, user credentials, and any other relevant details. Customization of these configurations is encouraged based on individual preferences and requirements.