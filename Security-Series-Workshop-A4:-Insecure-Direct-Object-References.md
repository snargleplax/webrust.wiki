# Vulnerability overview

[OWASP Top 10 2013 Item A4: Insecure Direct Object References](https://www.owasp.org/index.php/Top_10_2013-A4-Insecure_Direct_Object_References)

# Setup

## Install Rust

```
curl -sSf https://static.rust-lang.org/rustup.sh | sh
```

Password will be required during install.

## Clone and run the demo

Make sure you have Docker running.

```
# Clone this repo
git clone git@github.com:snargleplax/webrust
cd webrust

# Check out the branch for this workshop
git checkout owasp-a4

# Create and run the database
make create && make start

# Run the web server (cargo is the Rust build tool)
cargo run
```

# Exercise

Discover and exploit an insecure direct object reference security vulnerability.

**BONUS:** Fix it.

See target system [`README.md`](https://github.com/snargleplax/webrust/blob/owasp-a4/README.md).

# Tools

_TODO: some resources will be provided to facilitate the exercise._

# Teardown

When you're done, decommission the workshop environment:

```
# Stop and tear down the DB
make stop && make remove
```
