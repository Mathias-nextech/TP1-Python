# TP Flask + Jinja (sans base de données) — CRUD de posts

Ce mini‑TP vous fait créer, une petite application Flask qui gère des posts (titre + contenu) en mémoire, avec des templates Jinja. Pas de base de données.

## Objectifs pédagogiques

- Comprendre la structure minimale d’une app Flask.
- Manipuler les routes (GET/POST), les formulaires HTML et les redirections.
- Rendre des pages avec Jinja2 (layout, includes, boucles, conditions).
- Implémenter un CRUD complet sans base de données (stockage en mémoire).

## Prérequis

- Python 3.10+ installé
- Notions de base Flask/Jinja et HTML forms
- Connaître venv et pip

## Démarrage rapide

Cloner/créer un dossier de projet, puis créer un venv et installer Flask:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows (PowerShell)
# .venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install flask
```

Arborescence recommandée:
```
flask_posts/
├─ app.py
├─ templates/
│  ├─ base.html
│  ├─ index.html        # liste des posts
│  ├─ show.html         # détail
│  ├─ new.html          # formulaire création
│  └─ edit.html         # formulaire édition
└─ static/
   └─ styles.css        # (optionnel)
```

Lancer l’app:

```bash
export FLASK_APP=app.py       # Windows (cmd): set FLASK_APP=app.py
export FLASK_DEBUG=1          # dev uniquement
flask run
```

Accéder à http://127.0.0.1:5000

## Énoncé

Implémentez un CRUD "posts" en mémoire:

- C: créer un post
- R: lister tous les posts, afficher un post
- U: modifier un post
- D: supprimer un post

Un post possède au minimum:

    id (int), titre (str), contenu (str), date_creation (str ou datetime)

Pas de base de données: utilisez une liste Python en mémoire et un compteur d’IDs.

## Spécifications fonctionnelles

- Page d’accueil "/" affiche la liste des posts (titre, extrait du contenu, lien "Voir", lien "Modifier", bouton "Supprimer").
- "/posts/new" (GET) affiche un formulaire de création; (POST) crée puis redirige vers "/".
- "/posts/<id>" affiche le détail d’un post.
- "/posts/<id>/edit" (GET/POST) édite un post puis redirige vers "/posts/<id>".
- "/posts/<id>/delete" (POST) supprime le post puis redirige vers "/".

## Ergonomie minimale:

- Validation: titre et contenu requis.
- Affichage d’un message flash en cas de succès/erreur.
- Gabarit de base "base.html" avec un bloc de contenu.

## Contraintes techniques

- Stockage en mémoire: liste globale POSTS et compteur d’IDs via itertools.count.
- Templates Jinja avec héritage (base.html + blocs).
- Pas de Flask‑WTF, pas de DB, pas de sessions obligatoires (vous pouvez utiliser flash avec un SECRET_KEY simple).
- Méthodes HTTP adaptées: GET pour lecture, POST pour création/édition/suppression.

## Squelette minimal
```python
app.py

from datetime import datetime
from itertools import count
from flask import Flask, render_template, request, redirect, url_for, flash, abort

app = Flask(__name__)
app.config["SECRET_KEY"] = "dev-secret-change-me"  # pour flash en local

# Stockage en mémoire
POSTS = []  # chaque post: {"id": int, "title": str, "content": str, "created_at": str}
_next_id = count(1)

def get_post_or_404(pid: int):
    for p in POSTS:
        if p["id"] == pid:
            return p
    abort(404)

@app.route("/")
def index():
    # tri inverse par id (plus récent en premier)
    posts = sorted(POSTS, key=lambda p: p["id"], reverse=True)
    return render_template("index.html", posts=posts)

@app.route("/posts/new", methods=["GET", "POST"])
def new_post():
    if request.method == "POST":
        title = (request.form.get("title") or "").strip()
        content = (request.form.get("content") or "").strip()
        if not title or not content:
            flash("Titre et contenu sont requis.", "error")
            return render_template("new.html", title=title, content=content), 400
        post = {
            "id": next(_next_id),
            "title": title,
            "content": content,
            "created_at": datetime.now().strftime("%Y-%m-%d %H:%M"),
        }
        POSTS.append(post)
        flash("Post créé avec succès.", "success")
        return redirect(url_for("index"))
    return render_template("new.html")

@app.route("/posts/<int:pid>")
def show_post(pid):
    post = get_post_or_404(pid)
    return render_template("show.html", post=post)

@app.route("/posts/<int:pid>/edit", methods=["GET", "POST"])
def edit_post(pid):
    post = get_post_or_404(pid)
    if request.method == "POST":
        title = (request.form.get("title") or "").strip()
        content = (request.form.get("content") or "").strip()
        if not title or not content:
            flash("Titre et contenu sont requis.", "error")
            return render_template("edit.html", post=post), 400
        post["title"] = title
        post["content"] = content
        flash("Post modifié.", "success")
        return redirect(url_for("show_post", pid=pid))
    return render_template("edit.html", post=post)

@app.route("/posts/<int:pid>/delete", methods=["POST"])
def delete_post(pid):
    post = get_post_or_404(pid)
    POSTS.remove(post)
    flash("Post supprimé.", "success")
    return redirect(url_for("index"))

if __name__ == "__main__":
    app.run(debug=True)
```

```jinja
<!-- templates/base.html -->

<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <title>{% block title %}Mini Blog{% endblock %}</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}">
</head>
<body>
  <header>
    <h1><a href="{{ url_for('index') }}">Mini Blog</a></h1>
    <nav><a href="{{ url_for('new_post') }}">Nouveau post</a></nav>
  </header>

  {% with messages = get_flashed_messages(with_categories=true) %}
    {% if messages %}
      <ul class="flash">
        {% for cat, msg in messages %}
          <li class="flash-{{ cat }}">{{ msg }}</li>
        {% endfor %}
      </ul>
    {% endif %}
  {% endwith %}

  <main>
    {% block content %}{% endblock %}
  </main>

  <footer><small>&copy; {{ 2025 }}</small></footer>
</body>
</html>
```

```jinja
<!-- templates/index.html -->

{% extends "base.html" %}
{% block title %}Liste des posts{% endblock %}
{% block content %}
  <h2>Posts</h2>
  {% if posts %}
    <ul>
      {% for p in posts %}
        <li>
          <strong>{{ p.title }}</strong>
          <small>({{ p.created_at }})</small><br>
          {{ p.content[:120] ~ ('…' if p.content|length > 120 else '') }}<br>
          <a href="{{ url_for('show_post', pid=p.id) }}">Voir</a> |
          <a href="{{ url_for('edit_post', pid=p.id) }}">Modifier</a>
          <form action="{{ url_for('delete_post', pid=p.id) }}" method="post" style="display:inline">
            <button type="submit" onclick="return confirm('Supprimer ce post ?')">Supprimer</button>
          </form>
        </li>
      {% endfor %}
    </ul>
  {% else %}
    <p>Aucun post pour le moment.</p>
  {% endif %}
{% endblock %}
```

```jinja
<!-- templates/new.html -->

{% extends "base.html" %}
{% block title %}Nouveau post{% endblock %}
{% block content %}
  <h2>Nouveau post</h2>
  <form method="post">
    <label>Titre<br><input name="title" value="{{ title or '' }}" required></label><br>
    <label>Contenu<br><textarea name="content" rows="6" required>{{ content or '' }}</textarea></label><br>
    <button type="submit">Créer</button>
  </form>
{% endblock %}
```

```jinja
<!-- templates/show.html -->

{% extends "base.html" %}
{% block title %}{{ post.title }}{% endblock %}
{% block content %}
  <article>
    <h2>{{ post.title }}</h2>
    <p><small>Créé le {{ post.created_at }}</small></p>
    <p style="white-space: pre-line">{{ post.content }}</p>
  </article>
  <p>
    <a href="{{ url_for('edit_post', pid=post.id) }}">Modifier</a> |
    <a href="{{ url_for('index') }}">Retour</a>
  </p>
{% endblock %}
```

```jinja
<!-- templates/edit.html -->

{% extends "base.html" %}
{% block title %}Éditer: {{ post.title }}{% endblock %}
{% block content %}
  <h2>Éditer</h2>
  <form method="post">
    <label>Titre<br><input name="title" value="{{ post.title }}" required></label><br>
    <label>Contenu<br><textarea name="content" rows="6" required>{{ post.content }}</textarea></label><br>
    <button type="submit">Enregistrer</button>
  </form>
{% endblock %}
```
