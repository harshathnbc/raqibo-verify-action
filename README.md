# Raqibo verify - a check after every deploy

One step that asks [Raqibo](https://raqibo.com) to look at your website from outside, right after
a deploy, and fails the job when something is wrong:

| Check | Fails when |
| --- | --- |
| `answers` | the site does not answer, or answers with an error |
| `redirects` | the redirect chain drops from https to http |
| `certificate` | the certificate is untrusted, for another name, or expires within 14 days |
| `headers` | the security headers grade is below C |
| `domain` | the registration expires within 30 days, or is at risk |
| `email` | the SPF/DKIM/DMARC/DNSSEC/CAA grade is below C |

No account and no key. The checks are made by Raqibo's server, so they see the site as a visitor
does, not as the build machine does. They come from one place; a site that answers differently
by country is seen from there only.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # ... your deploy ...
      - uses: harshathnbc/raqibo-verify-action@v1
        with:
          site: example.com
```

## Inputs

| Input | Default | |
| --- | --- | --- |
| `site` | (required) | A hostname or an address. A bare name is checked over https. |
| `only` | all six | Run only these, comma-separated. |
| `skip` | none | Leave these out, comma-separated. |
| `min-grade` | `C` | Lowest grade accepted for `headers` and `email`. |
| `min-days` | `14` and `30` | Fewest days left for the certificate and the domain. |
| `max-age` | none | Do not accept an answer older than this many seconds. |
| `unchecked` | `fail` | `warn` lets the job go on when a check could not be run. |
| `version` | `0.2.0` | The version of the [`raqibo`](https://www.npmjs.com/package/raqibo) package to run. |

The output `result` is `pass`, `fail` or `unchecked`.

## Three things worth knowing

- **A check that could not run is not a pass.** A rate limit or an unreachable API ends the step
  with exit code 2 and the word UNKNOWN, never with a green tick. Set `unchecked: warn` if a
  deploy should not wait on that.
- **Answers are kept for up to ten minutes** (30 seconds for `answers`). If the same site was
  checked just before the deploy, a check may be given that earlier answer; the output says how
  old each one is. `max-age: 60` refuses anything older and reports it as not checked.
- **Hosted runners share addresses.** The free checks are limited per address, and a runner's
  address is shared with other people's jobs, so a check is sometimes refused for a while. That
  shows as not checked.

A domain ending the registries publish no expiry for (some country endings) is always "not
checked": add `skip: domain` for those.

The same command runs anywhere Node 20 does: `npx raqibo verify example.com`
([documentation](https://raqibo.com/docs/cli)).

MIT licensed.
