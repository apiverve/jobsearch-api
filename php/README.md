# Job Search API - PHP Package

Job Search is a jobs API that searches the open positions at thousands of companies at once. Search by job title keywords, location, country, remote work, employment type, posting date or company, and get the newest matching jobs first, each with its title, company, location, country, workplace type, posting date and apply link. Paid plans add salary ranges, a minimum salary filter, larger pages and each job's full description.

## Installation

Install via Composer:

```bash
composer require apiverve/jobsearch
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```php
<?php

require_once 'vendor/autoload.php';

use APIVerve\Jobsearch\Client;

// Initialize the client
$client = new Client('YOUR_API_KEY');

// Make a request
$response = $client->execute([
    'keyword' => 'software engineer',
    'location' => 'New York',
    'country' => 'US',
    'remote' => true,
    'employmentType' => 'full-time',
    'postedSince' => '7d',
    'company' => 'airbnb',
    'minSalary' => 100000,
    'page' => 1,
    'cursor' => ''
]);

// Print the response
print_r($response);
```


### Error Handling

```php
use APIVerve\Jobsearch\Client;
use APIVerve\Jobsearch\Exceptions\APIException;
use APIVerve\Jobsearch\Exceptions\ValidationException;

try {
    $response = $client->execute(['keyword' => 'software engineer', 'location' => 'New York', 'country' => 'US', 'remote' => true, 'employmentType' => 'full-time', 'postedSince' => '7d', 'company' => 'airbnb', 'minSalary' => 100000, 'page' => 1, 'cursor' => '']);
    print_r($response['data']);
} catch (ValidationException $e) {
    echo "Validation error: " . implode(', ', $e->getErrors());
} catch (APIException $e) {
    echo "API error: " . $e->getMessage();
    echo "Status code: " . $e->getStatusCode();
}
```

### Debug Mode

```php
// Enable debug logging
$client = new Client(
    apiKey: 'YOUR_API_KEY',
    debug: true
);
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "page": 1,
    "count": 3,
    "hasMore": true,
    "scanTruncated": false,
    "nextCursor": "eyJwIjoyLCJ0IjoiMjAyNi0xMi0wOVQxNToyMjo1MS4wMDBaIiwiaSI6IjBmMWMzMWMyMzIzNzI1MGQ0ODMxIiwiaCI6IjZiNGM1NGE3YmVhZCJ9",
    "jobs": [
      {
        "id": "7b25197310683f1564b9",
        "title": "2027 Summer Intern, BS, Infrastructure Software Engineer, Simulation",
        "company": "Waymo",
        "location": "Mountain View, California, United States",
        "locations": [
          "Mountain View, California, United States"
        ],
        "country": "US",
        "remote": false,
        "workplaceType": null,
        "employmentType": null,
        "postedAt": "2026-12-09T19:38:30.000Z",
        "url": "https://careers.withwaymo.com/jobs?gh_jid=8465430",
        "applyUrl": "https://careers.withwaymo.com/jobs?gh_jid=8465430",
        "salary": {
          "min": null,
          "max": null,
          "currency": null,
          "interval": null
        }
      },
      {
        "id": "7c8a8a94c37585f3efb0",
        "title": "Chip Physical Design Engineer",
        "company": "Anthropic",
        "location": "San Francisco, CA",
        "locations": [
          "San Francisco, CA",
          "US"
        ],
        "country": "US",
        "remote": false,
        "workplaceType": "onsite",
        "employmentType": null,
        "postedAt": "2026-12-09T19:35:32.000Z",
        "url": "https://job-boards.greenhouse.io/anthropic/jobs/5506813008",
        "applyUrl": "https://job-boards.greenhouse.io/anthropic/jobs/5506813008",
        "salary": {
          "min": null,
          "max": null,
          "currency": null,
          "interval": null
        }
      },
      {
        "id": "c642ea2c54d8066fc2ea",
        "title": "Applications Engineer, Sr.",
        "company": "Bosch Group",
        "location": "Lincolnshire, IL, United States",
        "locations": [
          "Lincolnshire, IL, United States"
        ],
        "country": "US",
        "remote": false,
        "workplaceType": "onsite",
        "employmentType": "full-time",
        "postedAt": "2026-12-09T19:03:00.480Z",
        "url": "https://jobs.smartrecruiters.com/BoschGroup/744000166297430",
        "applyUrl": "https://jobs.smartrecruiters.com/BoschGroup/744000166297430-applications-engineer-sr-?oga=true",
        "salary": {
          "min": null,
          "max": null,
          "currency": null,
          "interval": null
        }
      }
    ]
  }
}
```

## Requirements

- PHP 7.4 or higher
- Guzzle HTTP client

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/jobsearch?utm_source=packagist&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/jobsearch?utm_source=php&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/jobsearch?utm_source=php&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This package is available under the [MIT License](LICENSE).
