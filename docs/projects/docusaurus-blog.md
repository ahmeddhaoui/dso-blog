# Docusaurus Developer Blog

A developer blog and documentation website built with Docusaurus, designed to document technical topics, development workflows, and project implementations.

## TOC

- [Quickstart](#quickstart)
- [Description](#description)
- [Configuration](#configuration)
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
2. Install the project dependencies using `npm install`.
3. Start the local development server using `npm start`.
4. Build the website using `npm run build`.

## Description

The project uses Docusaurus as a static site generator to create and maintain technical documentation and blog posts.

The following changes have been implemented so far:

- Customized the Docusaurus configuration.
- Configured dynamic blog navigation.
- Improved footer link handling by dynamically accessing the last available link group.
- Added safe property access using optional chaining to prevent runtime errors.
- Updated the deployment instructions in the README.

## Configuration

The blog can be enabled or disabled through the `blogEnabled` configuration option. When enabled, a blog link is automatically added to the navigation bar and the last available footer link group.

## Deployment

The website is automatically deployed to GitHub Pages using a preconfigured GitHub Actions workflow. The deployment is triggered whenever a commit is pushed to the `main` branch.

## Further References

- [Docusaurus Documentation](https://docusaurus.io/docs)
- [Docusaurus Configuration](https://docusaurus.io/docs/api/docusaurus-config)
- [GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Pages](https://docs.github.com/en/pages)
