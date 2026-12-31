# Docusaurus Developer Blog

A developer blog and documentation website built with Docusaurus, designed to document technical topics, development workflows, and project implementations.

## TOC

- [Quickstart](#quickstart)
- [Description](#description)
- [Tech Stack](#tech-stack)
- [Configuration](#configuration)
    - [Blog](#blog)
    - [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Further References](#further-references)

import GithubLinkAdmonition from '@site/src/components/GithubLinkAdmonition';

<GithubLinkAdmonition
    link="https://github.com/spmse/dev-blog-template"
    title="GitHub Tip"
    type="tip"
>
    Check out this repository to see the original template and implementation.
</GithubLinkAdmonition>

## Quickstart

1. Clone the project repository.

   ```bash
   git clone <repository-url>
   ```

2. Install the project dependencies.

   ```bash
   npm install
   ```

3. Start the local development server.

   ```bash
   npm start
   ```

4. Build the website.

   ```bash
   npm run build
   ```

## Description

The project uses Docusaurus as a static site generator to create and maintain technical documentation and blog posts.

The following changes have been implemented so far:

- Customized the Docusaurus configuration.
- Configured dynamic blog navigation.
- Improved footer link handling by dynamically accessing the last available link group.
- Added safe property access using optional chaining to prevent runtime errors.
- Updated the deployment instructions in the README.
## Tech Stack

| Technology | Version |
|---|---|
| Docusaurus | 3.10.2 |
| React | ^19.3.1 |
| TypeScript | ~7.0.2 |
| MDX | ^3.0.0 |
| Node.js | >=26.0 |
| GitHub Actions | CI/CD |
| GitHub Pages | Hosting |
## Configuration
### Blog
The blog can be enabled or disabled through the `blogEnabled` in file `docusaurus.config.ts` configuration option. When enabled, a blog link is automatically added to the navigation bar and the last available footer link group or changing the constant variable in `.env` file. 

### Environment Variables
The project uses environment variables to centralize configuration settings.
This allows the website to be easily customized without modifying the
Docusaurus configuration directly.

| Variable | Description |
|---|---|
| `DEPLOYMENT_URL` | Public URL of the deployed website. |
| `DEPLOYMENT_BRANCH` | Branch used for deployment. |
| `BASE_URL` | Base path of the website. |
| `GITHUB_ORG` | GitHub organization or username. |
| `GITHUB_PROJECT` | GitHub project name. |
| `GIT_REPOSITORY_URL` | URL of the Git repository. |
| `BLOG_ENABLED` | Enables or disables the blog functionality. |

## Deployment

The website is automatically deployed to GitHub Pages using a preconfigured GitHub Actions workflow. The deployment is triggered whenever a commit is pushed to the `main` branch.

## Further References

- [Docusaurus Documentation](https://docusaurus.io/docs)
- [Docusaurus Configuration](https://docusaurus.io/docs/api/docusaurus-config)
- [GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Pages](https://docs.github.com/en/pages)
