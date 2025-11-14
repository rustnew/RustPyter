# RustPyter - Guide Complet pour Rust dans Jupyter

## 📖 Table des Matières
- [Introduction](#introduction)
- [Installation](#installation)
- [Configuration](#configuration)
- [Utilisation Basique](#utilisation-basique)
- [Fonctionnalités Avancées](#fonctionnalités-avancées)
- [Réseaux de Neurones](#réseaux-de-neurones)
- [Graphiques et Visualisation](#graphiques-et-visualisation)
- [Best Practices](#best-practices)
- [Dépannage](#dépannage)

## 🚀 Introduction

### Qu'est-ce que RustPyter ?

RustPyter est l'écosystème permettant d'exécuter du code Rust dans des notebooks Jupyter via **evcxr** (Evaluation Context for Rust). Cette combinaison puissante vous permet de bénéficier de la performance et de la sécurité de Rust avec l'interactivité de Jupyter.

### Pourquoi utiliser Rust dans Jupyter ?

| Avantage | Description |
|----------|-------------|
| 🚀 **Performance** | Rust offre des performances natives, bien supérieures à Python |
| 🛡️ **Sécurité** | Système de ownership élimine les erreurs mémoire |
| 📊 **Data Science** | Parfait pour le traitement de données intensif |
| 🔬 **Recherche** | Idéal pour les simulations et calculs scientifiques |
| 🎯 **Productivité** | Combinaison de la rapidité de développement (Jupyter) et d'exécution (Rust) |

## 📥 Installation

### Prérequis

1. **Installer Rust** :
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
```

2. **Installer Jupyter** :
```bash
pip install jupyterlab
# ou
pip install notebook
```

### Installation d'evcxr

```bash
# Installer l'évaluateur Rust pour Jupyter
cargo install evcxr_jupyter
evcxr_jupyter --install
```

### Vérification de l'installation

```bash
# Vérifier que Rust est installé
rustc --version

# Vérifier que evcxr est installé
evcxr_jupyter --version

# Lancer Jupyter
jupyter notebook
```

## ⚙️ Configuration

### Kernel Rust dans Jupyter

Après installation, le kernel Rust devrait apparaître dans Jupyter :

```bash
jupyter kernelspec list
# Vous devriez voir : rust
```

### Structure d'un notebook Rust

Un notebook Rust se compose de cellules de code et de markdown, similaires à Python, mais avec la syntaxe Rust.

## 🎯 Utilisation Basique

### Première cellule

```rust
// Cellule 1 : Déclaration de variables
let x = 10;
let y = 20;
let z = x + y;
println!("La somme est : {}", z);
```

```rust
// Cellule 2 : Réutilisation des variables
let resultat = z * 2;
println!("Résultat doublé : {}", resultat);
```

### Gestion des dépendances

```rust
// Ajouter une dépendance
:dep ndarray = "0.15"
:dep serde = { version = "1.0", features = ["derive"] }

// Maintenant vous pouvez l'utiliser
use ndarray::Array;
let array = Array::from_vec(vec![1, 2, 3, 4]);
println!("{:?}", array);
```

### Fonctions et structures

```rust
// Définir une structure
struct Point {
    x: f64,
    y: f64,
}

impl Point {
    fn new(x: f64, y: f64) -> Self {
        Point { x, y }
    }
    
    fn distance(&self, other: &Point) -> f64 {
        ((self.x - other.x).powi(2) + (self.y - other.y).powi(2)).sqrt()
    }
}

// Utilisation
let p1 = Point::new(0.0, 0.0);
let p2 = Point::new(3.0, 4.0);
println!("Distance : {}", p1.distance(&p2));
```

## 🔥 Fonctionnalités Avancées

### Commandes spéciales evcxr

| Commande | Description |
|----------|-------------|
| `:help` | Affiche l'aide |
| `:dep` | Ajoute une dépendance |
| `:extern` | Importe un crate externe |
| `:clear` | Efface le contexte |
| `:time` | Mesure le temps d'exécution |

### Exemple de commandes

```rust
// Ajouter une dépendance avec des features
:dep plotters = { version = "0.3", features = ["evcxr"] }

// Mesurer le temps
:time
let mut sum = 0;
for i in 0..1_000_000 {
    sum += i;
}
println!("Somme : {}", sum);
```

### Gestion des erreurs

```rust
// Gestion robuste des erreurs dans les notebooks
fn diviser(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        Err("Division par zéro !".to_string())
    } else {
        Ok(a / b)
    }
}

// Utilisation avec pattern matching
match diviser(10.0, 2.0) {
    Ok(resultat) => println!("Résultat : {}", resultat),
    Err(e) => println!("Erreur : {}", e),
}
```

## 🧠 Réseaux de Neurones

### Structure de base

```rust
:dep ndarray = "0.15"
:dep ndarray-rand = "0.14"
:dep rand = "0.8"

use ndarray::{Array2, Array1, array};

struct NeuralNetwork {
    weights1: Array2<f64>,
    weights2: Array2<f64>,
    bias1: Array1<f64>,
    bias2: Array1<f64>,
    learning_rate: f64,
}

impl NeuralNetwork {
    fn new(input_size: usize, hidden_size: usize, output_size: usize) -> Self {
        let distribution = rand::distributions::Uniform::new(-1.0, 1.0);
        
        NeuralNetwork {
            weights1: Array2::random((input_size, hidden_size), distribution),
            weights2: Array2::random((hidden_size, output_size), distribution),
            bias1: Array1::random(hidden_size, distribution),
            bias2: Array1::random(output_size, distribution),
            learning_rate: 0.1,
        }
    }
    
    fn sigmoid(&self, x: &Array2<f64>) -> Array2<f64> {
        x.mapv(|x| 1.0 / (1.0 + (-x).exp()))
    }
    
    fn sigmoid_derivative(&self, x: &Array2<f64>) -> Array2<f64> {
        x * &(1.0 - x)
    }
}
```

### Entraînement et prédiction

```rust
impl NeuralNetwork {
    fn forward(&self, inputs: &Array2<f64>) -> (Array2<f64>, Array2<f64>) {
        let hidden_input = inputs.dot(&self.weights1) + &self.bias1;
        let hidden_output = self.sigmoid(&hidden_input);
        
        let final_input = hidden_output.dot(&self.weights2) + &self.bias2;
        let final_output = self.sigmoid(&final_input);
        
        (hidden_output, final_output)
    }
    
    fn train(&mut self, inputs: &Array2<f64>, targets: &Array2<f64>, epochs: usize) {
        for epoch in 0..epochs {
            let (hidden_output, final_output) = self.forward(inputs);
            
            // Backpropagation
            let output_error = targets - &final_output;
            let output_delta = &output_error * &self.sigmoid_derivative(&final_output);
            
            let hidden_error = output_delta.dot(&self.weights2.t());
            let hidden_delta = &hidden_error * &self.sigmoid_derivative(&hidden_output);
            
            // Mise à jour des poids
            self.weights2 = &self.weights2 + &hidden_output.t().dot(&output_delta) * self.learning_rate;
            self.weights1 = &self.weights1 + &inputs.t().dot(&hidden_delta) * self.learning_rate;
            
            if epoch % 1000 == 0 {
                let loss = output_error.mapv(|x| x.powi(2)).mean().unwrap();
                println!("Epoch: {}, Loss: {:.4}", epoch, loss);
            }
        }
    }
    
    fn predict(&self, inputs: &Array2<f64>) -> Array2<f64> {
        let (_, output) = self.forward(inputs);
        output
    }
}
```

### Exemple complet XOR

```rust
fn main() {
    println!("🚀 Création du réseau de neurones...");
    
    let mut nn = NeuralNetwork::new(2, 4, 1);
    
    // Données XOR
    let inputs = array![
        [0.0, 0.0],
        [0.0, 1.0],
        [1.0, 0.0],
        [1.0, 1.0]
    ];
    
    let targets = array![
        [0.0],
        [1.0],
        [1.0],
        [0.0]
    ];
    
    println!("🎯 Entraînement...");
    nn.train(&inputs, &targets, 10000);
    
    println!("📊 Prédictions:");
    let predictions = nn.predict(&inputs);
    
    for i in 0..inputs.nrows() {
        println!("Input: {:?} -> Target: {:.1}, Prediction: {:.4}", 
                 inputs.row(i), targets[[i, 0]], predictions[[i, 0]]);
    }
}

main();
```

## 📊 Graphiques et Visualisation

### Installation des dépendances graphiques

```rust
:dep plotters = { version = "0.3", features = ["evcxr"] }
:dep ndarray = "0.15"
```

### Graphique simple

```rust
use plotters::prelude::*;

evcxr_figure((800, 600), |root| {
    let x_data: Vec<f64> = (0..100).map(|x| x as f64 * 0.1).collect();
    let y_data: Vec<f64> = x_data.iter().map(|x| x.sin()).collect();
    
    root.fill(&WHITE)?;
    
    let mut chart = ChartBuilder::on(&root)
        .caption("Fonction Sinus", ("sans-serif", 30))
        .margin(10)
        .x_label_area_size(40)
        .y_label_area_size(40)
        .build_cartesian_2d(0.0f64..10.0f64, -1.0f64..1.0f64)?;
    
    chart.configure_mesh()
        .x_desc("x")
        .y_desc("sin(x)")
        .draw()?;
    
    chart.draw_series(LineSeries::new(
        x_data.iter().zip(y_data.iter()).map(|(x, y)| (*x, *y)),
        &RED,
    ))?.label("sin(x)");
    
    chart.configure_series_labels()
        .background_style(&WHITE.mix(0.8))
        .border_style(&BLACK)
        .draw()?;
    
    Ok(())
});
```

### Graphiques multiples

```rust
use plotters::prelude::*;

let x: Vec<f64> = (0..50).map(|i| i as f64 * 0.2).collect();
let y1: Vec<f64> = x.iter().map(|x| x.sin()).collect();
let y2: Vec<f64> = x.iter().map(|x| x.cos()).collect();

evcxr_figure((900, 600), |root| {
    root.fill(&WHITE)?;
    
    let mut chart = ChartBuilder::on(&root)
        .caption("Fonctions Trigonométriques", ("sans-serif", 30))
        .margin(10)
        .x_label_area_size(40)
        .y_label_area_size(40)
        .build_cartesian_2d(0.0f64..10.0f64, -1.5f64..1.5f64)?;
    
    chart.configure_mesh().draw()?;
    
    chart.draw_series(LineSeries::new(
        x.iter().zip(y1.iter()).map(|(&x, &y)| (x, y)),
        &RED,
    ))?.label("sin(x)");
    
    chart.draw_series(LineSeries::new(
        x.iter().zip(y2.iter()).map(|(&x, &y)| (x, y)),
        &BLUE,
    ))?.label("cos(x)");
    
    chart.configure_series_labels().draw()?;
    
    Ok(())
});
```

## 💡 Best Practices

### Organisation du code

1. **Cellules courtes** : Gardez les cellules de code courtes et focales
2. **Dépendances en haut** : Placez toutes les dépendances au début
3. **Fonctions réutilisables** : Créez des fonctions pour du code répétitif
4. **Documentation** : Utilisez les cellules Markdown pour documenter

### Gestion de la mémoire

```rust
// ✅ Bon - utilisation de références
fn process_data(data: &[f64]) -> f64 {
    data.iter().sum()
}

// ❌ Éviter - copies inutiles
fn process_data_bad(data: Vec<f64>) -> f64 {
    data.iter().sum()
}
```

### Performance

```rust
// Utilisation de ndarray pour les calculs numériques
:dep ndarray = "0.15"

use ndarray::Array2;

// ✅ Efficace - opérations vectorisées
let a = Array2::from_shape_vec((1000, 1000), vec![1.0; 1_000_000]).unwrap();
let b = Array2::from_shape_vec((1000, 1000), vec![2.0; 1_000_000]).unwrap();
let result = &a + &b;

// ❌ Lent - boucles manuelles
let mut result_slow = Array2::zeros((1000, 1000));
for i in 0..1000 {
    for j in 0..1000 {
        result_slow[[i, j]] = a[[i, j]] + b[[i, j]];
    }
}
```

## 🛠️ Dépannage

### Problèmes courants

1. **Graphiques non affichés** :
```rust
// Utiliser cette syntaxe
evcxr_figure((800, 600), |root| {
    // Votre code de graphique
    Ok(())
});
```

2. **Dépendances non trouvées** :
```rust
// Réinstaller le kernel
evcxr_jupyter --install
```

3. **Erreurs de compilation** :
```rust
// Vérifier la syntaxe Rust standard
// Les notebooks Rust utilisent du Rust standard
```

4. **Variables non trouvées** :
```rust
// S'assurer que les variables sont définies dans des cellules précédentes
// Ou redéfinir les variables nécessaires
```

### Commandes de débogage

```bash
# Vérifier l'installation
jupyter kernelspec list

# Réinstaller le kernel
cargo install evcxr_jupyter --force
evcxr_jupyter --install

# Mettre à jour Rust
rustup update
```

## 📚 Ressources supplémentaires

### Crates utiles

| Crate | Usage |
|-------|-------|
| `ndarray` | Arrays multidimensionnels |
| `plotters` | Graphiques et visualisation |
| `serde` | Sérialisation/désérialisation |
| `rand` | Génération de nombres aléatoires |
| `csv` | Lecture/écriture de fichiers CSV |
| `reqwest` | Requêtes HTTP |

### Exemples de code

```rust
// Chargement de données CSV
:dep csv = "1.1"
:dep serde = { version = "1.0", features = ["derive"] }

use serde::Deserialize;

#[derive(Debug, Deserialize)]
struct Record {
    x: f64,
    y: f64,
    label: String,
}

// Lecture de fichier
let mut rdr = csv::Reader::from_reader(std::fs::File::open("data.csv").unwrap());
for result in rdr.deserialize() {
    let record: Record = result.unwrap();
    println!("{:?}", record);
}
```

## 🎉 Conclusion

RustPyter combine la puissance de Rust avec la flexibilité de Jupyter, créant un environnement idéal pour :

- **Data Science** et analyse de données
- **Apprentissage automatique** et réseaux de neurones
- **Simulations scientifiques** et calculs numériques
- **Prototypage rapide** d'algorithmes complexes

Avec des performances exceptionnelles et une sécurité mémoire garantie, Rust dans Jupyter ouvre de nouvelles possibilités pour la recherche et le développement data.

**Happy Coding avec RustPyter!** 🦀
