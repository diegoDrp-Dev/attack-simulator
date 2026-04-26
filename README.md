#  Attack Simulator – Brute Force

This project simulates **brute force attacks** against an API protected with JWT authentication.

The goal is to test system behavior under unauthorized access attempts, generating events that can be analyzed by monitoring tools (SOC).

---

##  Features

* Simulation of multiple login attempts
* Password list (dictionary-based attack)
* Automated HTTP requests
* Integration with a secure API

---

##  Purpose

This project is part of a cybersecurity lab composed of:

* Secure API (backend with JWT authentication)
* Attack Simulator (this project)
* Mini SOC (under development)

---

##  Technologies

* Node.js
* Axios

---

##  Disclaimer

This project is intended for educational purposes only and should be used in controlled environments.

Do not use it against systems without proper authorization.

---

##  Integration

This simulator sends requests to a local API:

```bash
http://localhost:3000/login
```

---

##  Author

Diego
