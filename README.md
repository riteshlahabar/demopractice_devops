# DevOps Practice — Laravel on Docker, Jenkins & Kubernetes

A CI/CD practice project: a real Laravel application packaged in one Docker image, with a Jenkins pipeline that targets Kubernetes and installs Prometheus and Grafana through Helm.

**Stack:** Docker · Jenkins · Kubernetes · Helm · Prometheus · Grafana · Nginx · Supervisor · Laravel 13 · PHP 8.3

## Overview

The aim of this repository is the delivery setup, not the application. The workload is an ERP and eCommerce backend with a database, file uploads and a test suite. It is a learning project and still in progress: the image build and the pipeline have not been completed end to end yet.

## Container image

The [`Dockerfile`](Dockerfile) builds one image that runs the whole web tier:

- Starts from `php:8.3-fpm-alpine` and adds Nginx, Supervisor and the PHP extensions the app needs, including `pdo_mysql`, `gd`, `intl`, `zip` and `bcmath`
- Copies Composer from its official image and installs the dependencies with an optimised autoloader
- Uses [`nginx.conf`](nginx.conf) to serve `public/` on port 80 and pass PHP requests to PHP-FPM
- Uses [`supervisord.conf`](supervisord.conf) to run Nginx and PHP-FPM together and send their output to the container log

## Jenkins pipeline

The [`Jenkinsfile`](Jenkinsfile) is a declarative pipeline that runs on a Kubernetes agent, using the cluster's default pod template.

| Stage | What it does |
| --- | --- |
| Checkout Code | Checks out the repository from source control |
| Verify Environment | Creates `.env` from `.env.example` |
| Execute Laravel Tests | Placeholder: prints a message, does not run PHPUnit yet |
| Rolling Continuous Update | Downloads `kubectl` and runs `kubectl rollout restart` on the `laravel-app` deployment |
| Deploy Observability Stack | Installs Helm and deploys `kube-prometheus-stack` (Prometheus and Grafana) with rollback on failure |

A `post` block reports whether the run succeeded or failed.

## Sample application

A Laravel 13 backend with an admin panel, a public storefront and a versioned REST API:

- **B2B orders:** dealer, then the assigned salesman, then admin, then dispatch
- **B2C orders:** customer, then admin, then dispatch
- **HRMS:** GPS attendance, leave, expenses, payroll, targets and incentives for the sales team
- **Catalogue, inventory, invoices and reports**, with PDF documents through dompdf

The API is described in [`docs/API.md`](docs/API.md). The admin and storefront pages use the Fastkart theme, as noted in [`FASTKART_INTEGRATION.md`](FASTKART_INTEGRATION.md).

## Run the application locally

Requires PHP 8.3 or later, Composer and MySQL.

```bash
git clone https://github.com/riteshlahabar/demopractice_devops.git
cd demopractice_devops
composer install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database and set the `DB_*` values in `.env`, then:

```bash
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

The storefront opens at `http://localhost:8000/`, the admin panel at `/admin/login`, and the API health check at `/api/v1/health`. Change the seeded admin password before using the app anywhere else.

Tests run on an in-memory SQLite database with `composer test`.

---

**Ritesh Lahabar** — Flutter & Laravel developer, Amravati, India  
[GitHub](https://github.com/riteshlahabar) · [LinkedIn](https://www.linkedin.com/in/ritesh-lahabar-0a674b170)
