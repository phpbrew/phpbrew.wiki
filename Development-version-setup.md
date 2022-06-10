## Prerequisites

Please follow the [Requirements](https://github.com/phpbrew/phpbrew/wiki/Requirement) to install required packages in specific Linux distributions.

## Installation

* Running the `git clone https://github.com/phpbrew/phpbrew` to clone the repository with the `master` branch.
* Downloading the `composer.phar` with the `curl -sS https://getcomposer.org/installer | php` command.
* Running the `cd phpbrew/ ` to change the directory.
* Running the `php ~/composer.phar install -n` to install the required dependencies fir PHPBrew.
* Running the `./bin/phpbrew init` to initialize the development PHPBrew version.
* Once modifying some changes in PHP codes, it should run above of two steps again to reinstall the new development PHPBrew version.