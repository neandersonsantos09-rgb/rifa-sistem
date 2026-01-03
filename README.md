# rifa-sistem
Flask==3.0.0
Flask-SQLAlchemy==3.1.1
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()
from database import db

class Rifa(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    numero = db.Column(db.Integer, unique=True, nullable=False)
    comprador = db.Column(db.String(100), nullable=True)
    from flask import Flask, jsonify, request
from database import db
from models import Rifa

app = Flask(__name__)

# Banco local (SQLite)
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///rifa.db"
app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False

db.init_app(app)

# Criar banco e números da rifa
@app.before_first_request
def criar_banco():
    db.create_all()
    if Rifa.query.count() == 0:
        for i in range(1, 101):  # números de 1 a 100
            db.session.add(Rifa(numero=i))
        db.session.commit()

# Listar números
@app.route("/numeros", methods=["GET"])
def listar_numeros():
    numeros = Rifa.query.all()
    return jsonify([
        {
            "numero": n.numero,
            "comprador": n.comprador
        } for n in numeros
    ])

# Comprar número
@app.route("/comprar", methods=["POST"])
def comprar():
    data = request.json
    numero = data.get("numero")
    nome = data.get("nome")

    rifa = Rifa.query.filter_by(numero=numero).first()

    if not rifa:
        return jsonify({"erro": "Número inválido"}), 400

    if rifa.comprador:
        return jsonify({"erro": "Número já vendido"}), 400

    rifa.comprador = nome
    db.session.commit()

    return jsonify({"mensagem": "Número comprado com sucesso"})

# Sorteio (educacional)
@app.route("/sortear", methods=["GET"])
def sortear():
    import random
    vendidos = Rifa.query.filter(Rifa.comprador.isnot(None)).all()

    if not vendidos:
        return jsonify({"erro": "Nenhum número vendido"}), 400

    vencedor = random.choice(vendidos)
    return jsonify({
        "numero": vencedor.numero,
        "ganhador": vencedor.comprador
    })

if __name__ == "__main__":
    app.run(debug=True)
    Sistema educacional de rifa em Flask.
Objetivo: estudar backend, banco de dados e arquitetura web.
