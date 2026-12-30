# Ansible Galaxy Offline after an Attack: What to Check in Your Dependencies

Ansible Galaxy, the site where thousands of teams download components to automate servers, has been offline since December 26, 2026. Its team [confirmed a security incident](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041) and is still investigating.

Even if you do not use Ansible, the case raises a useful question: **do you know what your project downloads and where it comes from?**

## What is confirmed

The Ansible team confirmed three things: there was an incident, it rotated credentials and it closed every Galaxy session. When this article was written there was no return date.

## What the discoverers say

The security company Lava published [the technical details](https://lava.security/blog/ansible-galaxy-zero-day-breach). These are its findings, and the Ansible team has not yet given its own detailed account:

- The attack took place on December 7 and was discovered 19 days later.
- The attacker uploaded a crafted package. While generating its documentation, Galaxy **ran the code it contained**.
- That process had access to production credentials, and the results ended up in a public log.
- 31 Galaxy tokens and 62 GitHub user tokens were exposed, among other secrets.

Lava identified six malicious packages from the attacker. **It did not report that legitimate packages were altered**, but warns that it was possible.

## If you use Ansible

1. List the collections downloaded since December 7, including those in continuous integration and internal copies.
2. Keep the logs and files from those installations. Do not delete them.
3. Compare the files with copies or checksums saved earlier, not with the ones on Galaxy.
4. If you ever signed in to Galaxy with GitHub, revoke that permission in your account.
5. Change the tokens you use to publish.

## If you do not use Ansible

The same risk exists in npm, PyPI or any package registry. These measures help in all of them:

- **Keep the lock file** in the repository and install from it. In npm, that is `npm ci`.
- **Verify the content, not just the version.** Pinning a number does not prove the file is the same.
- **Give your automated processes only the permissions they need.** If something goes wrong, the damage is smaller.
- **Keep a copy of the essentials**, so you can release even when the registry is unavailable.

## The underlying lesson

The underlying mistake is a familiar one: running content from strangers in a place that can reach secrets.

Check whether your project does something similar. A common example is a continuous integration job that builds the code of any pull request and can also read the production keys.

## Conclusion

You cannot prevent an attack on a registry you depend on. You can decide how much it affects you.

Start with the simplest question: if you were told tomorrow that a package had been altered, **how long would it take you to know whether you installed it?**
