<div class="main-container">
    <!-- Sidebar -->
    <aside class="sidebar">
        <h3>Catégories</h3>
        <ul>
            <li><a href="#interactive-toys">Jouets interactifs</a></li>
            <li><a href="#programmable-toys">Robots programmables</a></li>
            <li><a href="#construction-toys">Cubes de construction</a></li>
        </ul>

        <h3>Autres informations</h3>
        <ul>
            <li><a href="#promotions">Promotions</a></li>
            <li><a href="#new-arrivals">Nouveautés</a></li>
            <li><a href="#best-sellers">Meilleures ventes</a></li>
        </ul>
    </aside>

    <!-- Contenu principal -->
    <div class="content">
        <!-- Ton contenu principal ici -->
        <section id="home">
            <h2>Des jouets intelligents pour les enfants curieux</h2>
            <p>Découvrez une collection de jouets éducatifs qui stimulent l'imagination et la créativité de vos enfants.</p>
        </section>

        <!-- Continue avec les autres sections... -->
    </div>
</div>
/* Style pour le conteneur principal */
.main-container {
    display: flex;
}

/* Sidebar */
.sidebar {
    width: 25%;
    background-color: #f4f4f4;
    padding: 20px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

.sidebar h3 {
    font-size: 18px;
    margin-bottom: 10px;
    color: #333;
}

.sidebar ul {
    list-style-type: none;
    padding: 0;
}

.sidebar ul li {
    margin-bottom: 10px;
}

.sidebar ul li a {
    color: #4CAF50;
    text-decoration: none;
    font-weight: bold;
}

.sidebar ul li a:hover {
    text-decoration: underline;
}

/* Contenu principal */
.content {
    width: 75%;
    padding: 20px;
}

/* Pour les petites résolutions */
@media (max-width: 768px) {
    .main-container {
        flex-direction: column;
    }

    .sidebar {
        width: 100%;
        margin-bottom: 20px;
    }

    .content {
        width: 100%;
    }
}
