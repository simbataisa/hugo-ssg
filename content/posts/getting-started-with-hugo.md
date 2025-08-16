---
title: "Getting Started with Hugo"
date: 2024-01-02T10:30:00Z
draft: false
tags: ["hugo", "tutorial", "getting-started"]
categories: ["tutorial"]
description: "A beginner's guide to getting started with Hugo static site generator."
---

# Getting Started with Hugo

Hugo is a fast and modern static site generator written in Go. Here's how to get started:

## Installation

On macOS, you can install Hugo using Homebrew:

```bash
brew install hugo
```

## Creating a New Site

Create a new Hugo site:

```bash
hugo new site my-site
cd my-site
```

## Adding Content

Create new content:

```bash
hugo new posts/my-first-post.md
```

## Running the Development Server

Start the development server:

```bash
hugo server -D
```

Your site will be available at `http://localhost:1313`.

## Building for Production

Build your site for production:

```bash
hugo
```

The generated site will be in the `public/` directory.

## Next Steps

- Choose and install a theme
- Customize your site configuration
- Add more content
- Deploy to your hosting provider

Happy building!