# Sync repo to two github accounts

To sync a local Git repository to two remote repositories, you can configure multiple remotes in your Git configuration. Here’s how you can set it up and push changes to both remotes:

0. Make sure you are either an owner or collaborator to both target repos. Go to Settings/collaborators in both repos and ensure you have write access.

1. Add Multiple Remotes
Suppose you already have a remote repository called origin. You can add a second remote called 'other' (or any name you prefer e.g 'Mary'):

Add a second remote

`git remote add other <URL_of_second_remote>`

Replace <URL_of_second_remote> with the URL of the second remote repository, such as the HTTPS or SSH URL.

2. Verify the Remotes

You can list all the configured remotes to make sure both are set up correctly:


`git remote -v`

This should output something like:


```
origin    <URL_of_first_remote> (fetch)
origin    <URL_of_first_remote> (push)
other     <URL_of_second_remote> (fetch)
other     <URL_of_second_remote> (push)
```

3. Push Changes to Both Remotes

Push to Both Remotes Individually
You can push changes to each remote individually by specifying the remote name:

`git push origin main`

`git push other main`

Replace main with the branch name you are using if it's different.