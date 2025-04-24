<!DOCTYPE html><html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>SERVICE DE RESTAURATION</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #fefefe; color: #333; }
    header { background: #fff; color: #333; padding: 20px; text-align: center; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    nav { margin-top: 15px; }
    nav a {
      margin: 0 15px;
      color: #c1121f;
      text-decoration: none;
      font-weight: bold;
      font-size: 16px;
      transition: color 0.3s ease;
    }
    nav a:hover {
      color: #000;
      text-decoration: underline;
    }
    section { padding: 40px 20px; }
    footer { text-align: center; background: #222; color: white; padding: 10px 0; }
    .whatsapp-btn {
      display: inline-block;
      background-color: #25D366;
      color: white;
      padding: 10px 20px;
      border-radius: 5px;
      text-decoration: none;
      font-weight: bold;
      margin-top: 10px;
    }
    .whatsapp-btn:hover {
      background-color: #1DA851;
    }
    form {
      display: flex;
      flex-direction: column;
      max-width: 400px;
      margin: 0 auto;
    }
    input, textarea {
      margin-bottom: 10px;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    input[type="submit"] {
      background-color: #c1121f;
      color: white;
      border: none;
      cursor: pointer;
      font-weight: bold;
    }
    input[type="submit"]:hover {
      background-color: #a10f19;
    }
    iframe {
      width: 100%;
      height: 300px;
      border: 0;
      margin-top: 20px;
    }
  </style>
  <script>
    function sendToWhatsApp(event) {
      event.preventDefault();
      const nom = document.getElementById("nom").value;
      const email = document.getElementById("email").value;
      const message = document.getElementById("message").value;
      const whatsappNumber = "2250170680002";
      const text = `Bonjour, je vous contacte depuis votre site web.\nNom : ${nom}\nEmail : ${email}\nMessage : ${message}`;
      const url = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(text)}`;
      window.open(url, '_blank');
    }
  </script>
</head>
<body>
  <header>
    <h1>SERVICE DE RESTAURATION</h1>
    <nav>
      <a href="#apropos">À propos</a>
      <a href="#services">Services</a>
      <a href="#galerie">Galerie</a>
      <a href="#paiement">Paiement</a>
      <a href="#contact">Contact</a>
      <a href="blog.html">Blog</a>
    </nav>
  </header>  <section id="apropos">
    <h2>À propos</h2>
    <p>Nous offrons des services complets pour vos événements : location de salles, décoration, traiteur, serveurs, location de voitures, vente de gâteaux, installation de caméras de surveillance et réservation de résidences.</p>
  </section>  <section id="services">
    <h2>Nos Services</h2>
    <ul>
      <li>Location de salles événementielles</li>
      <li>Décoration élégante et personnalisée</li>
      <li>Service traiteur complet</li>
      <li>Vente de gâteaux pour toutes occasions</li>
      <li>Serveurs professionnels</li>
      <li>Location de voitures de luxe</li>
      <li>Installation de caméras de surveillance</li>
      <li>Réservation de résidences</li>
    </ul>
  </section>  <section id="galerie">
    <h2>Galerie</h2>
    <p>Prochainement disponible : nos photos et vidéos d’événements réalisés.</p>
  </section>  <section id="paiement">
    <h2>Paiement</h2>
    <p>Vous pouvez effectuer un paiement via :</p>
    <ul>
      <li><strong>MTN Money</strong> : 05 56 28 64 65</li>
      <li><strong>Djamo</strong> : 4058 2200 3335 4108</li>
    </ul>
    <p>Après le paiement, veuillez nous contacter au <strong>+225 01 70 68 00 02</strong> ou via WhatsApp pour valider votre commande.</p>
    <a href="https://wa.me/2250170680002" class="whatsapp-btn" target="_blank">Nous contacter sur WhatsApp</a>
  </section>  <section id="contact">
    <h2>Contact</h2>
    <p>Email : contact@serviceresto.ci</p>
    <p>Téléphone : +225 01 70 68 00 02</p>
    <p>Localisation : Abobo PK18</p>
    <form onsubmit="sendToWhatsApp(event)">
      <input type="text" id="nom" placeholder="Votre nom" required />
      <input type="email" id="email" placeholder="Votre email" required />
      <textarea id="message" rows="5" placeholder="Votre message" required></textarea>
      <input type="submit" value="Envoyer sur WhatsApp" />
    </form>
    <iframe src="https://maps.google.com/maps?q=Abobo%20PK18&t=&z=13&ie=UTF8&iwloc=&output=embed"></iframe>
  </section>  <footer>
    <p>&copy; 2025 SERVICE DE RESTAURATION. Tous droits réservés.</p>
  </footer>
</body>
</html>