# Sendy - Self-Hosted Email Newsletter Application

A self-hosted email marketing and newsletter application built with PHP and MySQL.

## Features

- Create and send email campaigns
- Manage subscriber lists with custom fields
- Autoresponders and drip campaigns
- Campaign analytics (opens, clicks, bounces)
- RSS-to-email campaigns
- Template management
- Blacklist and suppression management
- Multi-brand support
- Custom domain support
- GDPR compliance features
- Amazon SES integration
- SMTP support for other email providers

## Requirements

- PHP 7.4+
- MySQL 5.7+
- Apache/Nginx web server
- Amazon SES account (or other SMTP provider)

## Installation

1. Clone this repository
2. Configure your web server to point to the project directory
3. Copy `includes/config.php` and update with your database credentials:
   ```php
   define('APP_PATH', 'http://your-domain.com');
   $dbHost = 'localhost';
   $dbUser = 'your_db_user';
   $dbPass = 'your_db_password';
   $dbName = 'your_db_name';
   ```
4. Run `_install.php` in your browser to set up the database
5. Configure your Amazon SES or SMTP settings in the application

## Configuration

Database settings are configured in `includes/config.php`.

## Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Guidelines

- Follow PSR-12 coding standards for PHP
- Write clear commit messages
- Add tests for new features when possible
- Update documentation as needed

## License

This project is open source and available under the MIT License. See the [LICENSE](LICENSE) file for details.
