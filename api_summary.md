# API Summary

## What is REST API?
REST API allows two applications to communicate
using HTTP methods. It helps exchange data
between client and server.

## HTTP Status Codes
- 200: Request successful.
- 404: Resource not found.

## jq Filter
The jq filter used is:
{name: .name, repos: .public_repos,
followers: .followers, joined: .created_at}

- name: GitHub username
- repos: Public repositories
- followers: Number of followers
- joined: Account creation date