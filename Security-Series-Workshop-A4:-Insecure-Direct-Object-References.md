# Security Series Workshop A4: Insecure Direct Object References

## Vulnerability overview

[OWASP Top 10 2013 Item A4: Insecure Direct Object References](https://www.owasp.org/index.php/Top_10_2013-A4-Insecure_Direct_Object_References)

## Setup

### Install Rust

```
curl -sSf https://static.rust-lang.org/rustup.sh | sh
```

Password will be required during install.

### Clone and run the demo

Make sure you have Docker running.

```
# Clone this repo
git clone git@github.com:snargleplax/webrust

# Check out the branch for this workshop
git checkout owasp-a4

# Create the database
make create

# Run the web server
make start
```

## Exercise

See the project README.md (on the `owasp-a4` branch) for app documentation.

Discover and exploit an insecure direct object reference security vulnerability.

## Teardown

When you're done, decommission the workshop environment:

```
# Stop the web server
make stop

# Tear down the DB
make remove
```
