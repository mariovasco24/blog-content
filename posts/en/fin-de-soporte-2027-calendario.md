# End of Support in 2027: What to Update and When

Software without support keeps working, and that is the problem. Nothing breaks and nobody complains, but new security flaws no longer get fixed.

These are the 2027 dates most likely to affect a development team, almost all taken from each project's official pages.

## What has already expired

- **PHP 8.2:** its security support [ended on December 31, 2026](https://www.esecurityplanet.com/vulnerabilities/news-php-82-end-of-support/).
- **PostgreSQL 14:** it got its final release on November 12, 2026.
- **Node.js 20:** it ended on April 30, 2026.

If you use any of these, start here before looking at the rest of the year.

## First half of 2027

- **January 12, Windows Server 2016:** [extended support](https://www.microsoft.com/en-us/windows-server/blog/2026/02/25/planning-ahead-for-windows-server-2016-end-of-support/) ends. Microsoft offers extended security updates for those who need more time.
- **March 31, Ruby 3.3:** this is the date the project expects.
- **April 30, Node.js 22:** as listed in the [official schedule](https://github.com/nodejs/Release). Node.js 24 runs until April 2028 and Node.js 26 until April 2029.

## Second half of 2027

- **October, Python 3.11:** the project [publishes the month](https://devguide.python.org/versions/) and may adjust the date.
- **November 11, PostgreSQL 15:** this is the date of its [final release](https://www.postgresql.org/support/versioning/).
- **December 31, PHP 8.3:** its [security support](https://www.php.net/supported-versions.php) ends.

## If you use AWS Lambda, check another date

The cloud has its own calendar. In [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html), the Node.js 22 runtime is deprecated on May 30, 2027. Python 3.11 and Java 8, 11 and 17 on Amazon Linux 2 follow on June 30.

August 31 brings the most awkward limit: **you will no longer be able to update functions** that use those runtimes. If you need to fix a bug that day, you will have to migrate first.

## A simple example plan

Imagine an API with Node.js 22 and PostgreSQL 15. The order would be:

- **January:** write down the versions running in production, not the ones on your computer.
- **February:** move the automated tests to Node.js 24 and fix whatever fails.
- **March:** update production, with a month to spare.
- **Second half:** rehearse the PostgreSQL change with a copy of the data and measure how long it takes.

These commands are enough to see what you have installed:

<pre class="code-block"><code>node --version&#10;php --version&#10;python3 --version&#10;psql --version</code></pre>

The last one shows the client version. To get the server version, run `SHOW server_version;` inside the database.

## Tips to avoid surprises

- **Put the dates in the team calendar**, with a reminder three months earlier.
- **Check Docker images too**, along with your continuous integration machines.
- **Don't jump to a version that is about to expire.** If you are migrating, pick one with several years ahead.
- **Update one thing at a time.** If something fails, you will know what caused it.

## Conclusion

End of support dates are known years in advance. Spending an hour in January comparing them with what you run in production costs far less than migrating in a hurry after a security flaw.
