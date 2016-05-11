At MC343 we have a project room. In this page, all relevant information about the room and resources should be collected.

# Todo

* More robust centralized login:
  * Replicate `shadow`, `group` and `passwd` (Can it be set to lookup on a specific host?)
  * ~Set up cron-job to replicate `/home`s~
  * ~Create a script for creating a new user~
  * ~Create a script for creating ssh-keys and adding them to `authorized_keys` (for ssh roaming across computers)~
  * ~Talk to support to enable external traffic on `stekspade.cs.umu.se:22`~
* Install MooseFS on `diskborste`
  * Fix a dedicated partition
  * Install stuff
  * Win!
* Install printer
  * Ask for a printer from support
* Set up passwords on a paper in the project room


# Computers

This is a short list of all computers:

* Grytvante
* ~~Stekspade~~ (offline? broken down?) (needs root keys)
* Pastaslev
* Diskborste
* Paltslev
* Yxa
* ~~Elvisp~~ (offline? broken down?) (needs root keys)
* Osthyvel (external ssh: `ssh -p 21022 user@int-nat.cs.umu.se`)

All computers have the following packages installed:

* git
* java-8-oracle
* emacs24
* apache2
* zsh
* slack
* chromium

## Osthyvel

### Specs

* OS: Debian 8

### Services

* SSH Login server (`ssh -p 21022 user@int-nat.cs.umu.se`)

## Grytvante

### Specs

* OS: Debian 8

### Services

* Sakai 10.6

## Stekspade

### Specs

* OS: Debian 8

### Services

* External SSH-Login server [not installed yet]
* LTI (apache)

## Pastaslev

### Specs

* OS: Debian 8

### Services

* Presentations via Projector

## Diskborste

### Specs

* OS: Debian 8
* X GB disk space reserved for MooseFS [not installed yet]

### Services

* MooseFS [not installed yet]

## Paltslev

### Specs

* OS: Debian 8

### Services

## Yxa

### Specs

* OS: Debian 8

### Services

## Elvisp 

### Specs

* OS: Debian 8

### Services
