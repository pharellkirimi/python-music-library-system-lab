# Music Library System (OOP)

A lightweight Object-Oriented Programming (OOP) application built in Python that instantiates individual songs while globally tracking analytics across the entire music library catalog via dynamic class metrics.

## Features
- **Instance Isolation**: Easily spin up single track entries with `name`, `artist`, and `genre` properties.
- **Automated Catalog Metrics**: Class-level state-tracking self-triggers upon creation to seamlessly compute total volume tracks, unique rosters, and specific genre/artist densities.

## Usage Reference

```python
# Instantiating elements automatically registers them to the global class tracker
song = Song("Texas Hold 'Em", "Beyonce", "Country")

print(Song.count)         # Displays total numbers of items built
print(Song.genre_count)   # Displays specific genre distribution dictionary