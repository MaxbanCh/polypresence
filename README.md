# PolyPresence -
Little project to have the Discord Rich Presence (RPC) linked to the course planning
The front will be write in Rust and the back will be done in Go

The front will receive the informations of the back and communicate with the Discord API to update the rich presence
The back will automatically update the information either manually through CLI, or automatically through an ICal and correspondance table.

# Installation -
## Front App -
```sh
    git clone 
    cd polypresence
    cargo build
    cargo run
```

## Back Deployement -

