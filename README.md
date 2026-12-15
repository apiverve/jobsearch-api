# [Job Search API](https://apiverve.com/marketplace/jobsearch?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)

Job Search is a jobs API that searches the open positions at thousands of companies at once. Search by job title keywords, location, country, remote work, employment type, posting date or company, and get the newest matching jobs first, each with its title, company, location, country, workplace type, posting date and apply link. Paid plans add salary ranges, a minimum salary filter, larger pages and each job&#x27;s full description.

The Job Search API provides a simple, reliable way to integrate job search functionality into your applications. Built for developers who need production-ready job search capabilities without the complexity of building from scratch.

**[View API Details →](https://apiverve.com/marketplace/jobsearch?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![API Status](https://img.shields.io/badge/Status-Active-green.svg)](https://apiverve.com/marketplace/jobsearch?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
[![Method](https://img.shields.io/badge/Method-GET-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Multi--Platform-orange.svg)](#installation)

**Available on:**
[![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/@apiverve/jobsearch)
[![NuGet](https://img.shields.io/badge/NuGet-004880?style=flat&logo=nuget&logoColor=white)](https://www.nuget.org/packages/APIVerve.API.JobSearch)
[![PyPI](https://img.shields.io/badge/PyPI-3776AB?style=flat&logo=python&logoColor=white)](https://pypi.org/project/apiverve-jobsearch/)
[![RubyGems](https://img.shields.io/badge/RubyGems-E9573F?style=flat&logo=rubygems&logoColor=white)](https://rubygems.org/gems/apiverve_jobsearch)
[![Packagist](https://img.shields.io/badge/Packagist-F28D1A?style=flat&logo=packagist&logoColor=white)](https://packagist.org/packages/apiverve/jobsearch)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)](#-go)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)](https://pub.dev/packages/apiverve_jobsearch)
[![JitPack](https://img.shields.io/badge/JitPack-2E7D32?style=flat&logo=android&logoColor=white)](#-android-jitpack)

---

## Quick Start

### Using JavaScript

```javascript
async function callJobSearchAPI() {
    try {
        const params = new URLSearchParams({
            keyword: 'software engineer',
            location: 'New York',
            country: 'US',
            remote: true,
            employmentType: 'full-time',
            postedSince: '7d',
            company: 'airbnb',
            page: 1
        });

        const response = await fetch(`https://api.apiverve.com/v1/jobsearch?${params}`, {
            method: 'GET',
            headers: {
                'x-api-key': 'YOUR_API_KEY_HERE'
            }
        });

        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error('Error:', error);
    }
}

callJobSearchAPI();
```

### Using cURL

```bash
curl -X GET "https://api.apiverve.com/v1/jobsearch?keyword=software%20engineer&location=New%20York&country=US&remote=true&employmentType=full-time&postedSince=7d&company=airbnb&page=1" \
  -H "x-api-key: YOUR_API_KEY_HERE"
```

**Get your API key:** [https://apiverve.com](https://apiverve.com)

**📁 For more examples, see the [examples folder](./examples/)**

---

## Installation

Choose your preferred programming language:

### 📦 NPM (JavaScript/Node.js)

```bash
npm install @apiverve/jobsearch
```

[**View NPM Package →**](https://www.npmjs.com/package/@apiverve/jobsearch) | [**Package Code →**](./npm/)

---

### 🔷 NuGet (.NET/C#)

```bash
dotnet add package APIVerve.API.JobSearch
```

[**View NuGet Package →**](https://www.nuget.org/packages/APIVerve.API.JobSearch) | [**Package Code →**](./nuget/)

---

### 🐍 Python (PyPI)

```bash
pip install apiverve-jobsearch
```

[**View PyPI Package →**](https://pypi.org/project/apiverve-jobsearch/) | [**Package Code →**](./python/)

---

### 💎 Ruby (RubyGems)

```bash
gem install apiverve_jobsearch
```

[**View RubyGems Package →**](https://rubygems.org/gems/apiverve_jobsearch) | [**Package Code →**](./ruby/)

---

### 🐘 PHP (Packagist)

```bash
composer require apiverve/jobsearch
```

[**View Packagist Package →**](https://packagist.org/packages/apiverve/jobsearch) | [**Package Code →**](./php/)

---

### 🎯 Dart (pub.dev)

```bash
dart pub add apiverve_jobsearch
```

[**View pub.dev Package →**](https://pub.dev/packages/apiverve_jobsearch) | [**Package Code →**](./dart/)

---

### 🤖 Android (JitPack)

```gradle
implementation 'com.github.apiverve:jobsearch-api:1.0.0'
```

[**Package Code →**](./android/)

---

### 🐹 Go

```bash
go get github.com/apiverve/jobsearch-api/go
```

[**Package Code →**](./go/)

---

## Why Use This API?

| Feature | Benefit |
|---------|---------|
| **Multi-language SDKs** | Native packages for JavaScript, Python, C#, Go, and Android |
| **Simple Integration** | Single API key authentication, consistent response format |
| **Production Ready** | 99.9% uptime SLA, served from 24 global regions |
| **Comprehensive Docs** | Full examples, OpenAPI spec, and dedicated support |

---

## Documentation

- 🏠 **API Home:** [Job Search API](https://apiverve.com/marketplace/jobsearch?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 📚 **API Reference:** [docs.apiverve.com/ref/jobsearch](https://docs.apiverve.com/ref/jobsearch)
- 📖 **OpenAPI Spec:** [openapi.yaml](./openapi.yaml)
- 💡 **Examples:** [examples/](./examples/)

---

## What Can You Build?

The Job Search API is commonly used for:

- **Web Applications** - Add job search features to your frontend or backend
- **Mobile Apps** - Native SDKs for Android development
- **Automation** - Integrate with n8n, Zapier, or custom workflows
- **SaaS Products** - Enhance your product with job search capabilities
- **Data Pipelines** - Process and analyze data at scale

---

## API Reference

### Authentication
All requests require an API key in the header:
```
x-api-key: YOUR_API_KEY_HERE
```

Get your API key: [https://apiverve.com](https://apiverve.com)

### Response Format

Every APIVerve endpoint returns the same envelope — check `status`, then read `data`:

```json
{
  "status": "ok",
  "error": null,
  "data": { ... }
}
```

### Example Response

A real response from the Job Search API:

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

---

## Support & Community

- 🏠 **API Home**: [Job Search API](https://apiverve.com/marketplace/jobsearch?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 💬 **Support**: [https://apiverve.com/contact](https://apiverve.com/contact)
- 🐛 **Issues**: [GitHub Issues](../../issues)
- 📖 **Documentation**: [https://docs.apiverve.com](https://docs.apiverve.com)
- 🌐 **Website**: [https://apiverve.com](https://apiverve.com)

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Security

For security concerns, please review our [Security Policy](SECURITY.md).

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

Built with ❤️ by [APIVerve](https://apiverve.com)

Copyright © 2026 APIVerve. All rights reserved.
