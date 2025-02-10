# Overview
A Murfey deployment is comprised of multiple components, illustrated in the diagram below. These consist of:

* A [RabbitMQ message broker](https://www.rabbitmq.com/) instance for passing messages between processing services
* A [PostgreSQL database](https://www.postgresql.org/) instance for keeping track of data collection and processing information
* The Murfey server which handles data collection registration and processing requests
* A Murfey client which watches for data and notifies the Murfey server

In addition there are optional components:

* ISPyB laboratory information management system for integration with user visit information and for processing results recording for display with the [PATo](https://github.com/DiamondLightSource/pato-frontend) web frontend
* A [Graylog](https://graylog.org/) instance for log recording

![murfey-components](https://github.com/user-attachments/assets/f26f1347-abdf-4997-bc86-39cb5a70a3bc)


# Configuration Files
## Client Configuration

## Machine Configuration

## Security Configuration

# Credentials Files
## PostgreSQL Database Credentials

## RabbitMQ Credentials

## [Optional] ISPyB Credentials