# Exoplanet Connection Network

A network science-based approach to analyze relationships between exoplanets using their physical and orbital characteristics.

## Overview

This project constructs an Exoplanet Connection Network where each exoplanet is represented as a node and connections are formed based on similarity in features such as mass, radius, and stellar magnitude.

The goal is to uncover hidden patterns, clusters, and influential exoplanets using graph-based analysis techniques.

## Key Features

* Network representation of exoplanets
* Similarity-based edge creation
* Centrality analysis to identify important planets
* Cluster and community detection
* Visualization of network structure

## Dataset

The dataset includes key attributes of exoplanets such as:

* Stellar Magnitude
* Mass (relative to Earth/Jupiter)
* Radius (relative to Earth/Jupiter)
* Orbital properties and discovery details 

## Methodology

* Nodes represent exoplanets
* Edges connect planets with similar features
* Graph analysis performed using NetworkX
* Centrality measures used:

  * Degree Centrality
  * Closeness Centrality
  * Betweenness Centrality
  * Katz Centrality
  * Eigenvector Centrality
  * Clustering Coefficient

## Results & Insights

* Identified key exoplanets acting as hubs and bridges in the network
* Observed distinct clusters indicating groups of similar planets
* Degree distribution suggests structured connectivity patterns
* Temporal analysis shows spikes in discoveries due to major missions
* Community detection reveals potential planetary families

## Tech Stack

* Python
* NetworkX
* Matplotlib
* NumPy
* Pandas

## Applications

* Exoplanet classification
* Astronomical data analysis
* Network science research
* Pattern discovery in space datasets
