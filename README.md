# Agrinho2026
let cestaX;
let frutas = [];
let lixo = [];
let pontos = 0;

function setup() {
  createCanvas(800, 500);
  cestaX = width / 2;

  for (let i = 0; i < 5; i++) {
    frutas.push(criarFruta());
  }

  for (let i = 0; i < 2; i++) {
    lixo.push(criarLixo());
  }
}

function draw() {
  background(135, 206, 235);

  // Campo
  fill(100, 200, 100);
  rect(0, 400, width, 100);

  // Sol
  fill(255, 220, 0);
  ellipse(700, 80, 80);

  // Título
  fill(0);
  textSize(24);
  text("Agro Futuro Forte e Sustentável", 220, 30);

  // Pontuação
  textSize(20);
  text("Pontos: " + pontos, 20, 30);

  // Instruções
  textSize(14);
  text("Use ← e → para mover a cesta", 20, 60);

  moverCesta();
  desenharCesta();

  atualizarFrutas();
  atualizarLixo();
}

function moverCesta() {
  if (keyIsDown(LEFT_ARROW)) {
    cestaX -= 7;
  }

  if (keyIsDown(RIGHT_ARROW)) {
    cestaX += 7;
  }

  cestaX = constrain(cestaX, 40, width - 40);
}

function desenharCesta() {
  fill(139, 69, 19);
  rectMode(CENTER);
  rect(cestaX, 450, 80, 40, 5);
}

function atualizarFrutas() {
  for (let f of frutas) {
    desenharFruta(f);

    f.y += 3;

    if (dist(cestaX, 450, f.x, f.y) < 50) {
      pontos++;
      f.x = random(width);
      f.y = -50;
    }

    if (f.y > height) {
      f.x = random(width);
      f.y = -50;
    }
  }
}

function atualizarLixo() {
  for (let l of lixo) {
    fill(120);
    rect(l.x, l.y, 25, 25);

    l.y += 4;

    if (dist(cestaX, 450, l.x, l.y) < 45) {
      pontos = max(0, pontos - 2);
      l.x = random(width);
      l.y = -50;
    }

    if (l.y > height) {
      l.x = random(width);
      l.y = -50;
    }
  }
}

function criarFruta() {
  return {
    x: random(width),
    y: random(-500, 0),
    tipo: floor(random(3))
  };
}

function criarLixo() {
  return {
    x: random(width),
    y: random(-500, 0)
  };
}

function desenharFruta(f) {

  if (f.tipo === 0) {
    // Maçã
    fill("red");
    ellipse(f.x, f.y, 30);
    fill("green");
    ellipse(f.x + 5, f.y - 15, 10);
  }

  else if (f.tipo === 1) {
    // Laranja
    fill("orange");
    ellipse(f.x, f.y, 30);
  }

  else {
    // Banana
    fill("yellow");
    arc(f.x, f.y, 35, 35, 0, PI);
  }
}
