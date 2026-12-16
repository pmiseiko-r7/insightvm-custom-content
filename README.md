# insightvm-custom-content

Custom vulnerability checks for InsightVM and Nexpose, each with its descriptor and solution.

## Install on a Security Console

You need a console you host yourself, file access to its host and a Global Administrator account. The steps follow Rapid7's guide, [Writing vulnerability checks](https://documentation.rapid7.com/nexpose/tune/writing-vulnerability-checks.htm).

1. Copy the files into `<install-dir>/plugins/java/1/CustomScanner/1/` on the console host. `<install-dir>` is usually `/opt/rapid7/nexpose` on Linux and `C:\Program Files\rapid7\nexpose` on Windows.

   ```bash
   sudo cp plugins/CustomScanner/custom-* /opt/rapid7/nexpose/plugins/java/1/CustomScanner/1/
   ```

   ```powershell
   Copy-Item plugins\CustomScanner\custom-* 'C:\Program Files\rapid7\nexpose\plugins\java\1\CustomScanner\1\'
   ```

2. Load them. On the console's Administration page, under Troubleshooting, open Run Commands and run `load content`. It can take several minutes and answers `Load Content command complete.`

3. Check `<install-dir>/nsc/logs/nsc.log`. `Loaded <n> vulnerabilities` is a load that worked. `Skipped importing <file>: <reason>` and `Error loading content: <message>` say what went wrong. A loaded vulnerability shows at `https://<console>:3780/vulnerability/vuln-summary.jsp?vulnid=<id>`.

Scan Engines need nothing installed: the console sends custom checks to its engines when a scan starts. Scan Engines hosted by Rapid7 do not receive them.

## Scan with a check

- Use a scan template that runs it. Full Audit runs every custom check that is not marked unsafe, as do the other built-in templates that don't select checks by category or type. In a template of your own, enable the check or one of its categories under Vulnerability Checks.
- Give the scan the credentials and access that the check's description asks for. A check that can't run reports nothing at all, so a missing finding means something only where the scan authenticated.
- A console keeps a result only for a finding. A clean or incomplete result is in the scan's XML Export and Report Card reports, and a clean one only when the template has Store invulnerable results selected.
- The Insight Agent does not run custom checks.

## Update or remove a check

To update, copy the changed files over the installed ones and run `load content` again. When the `.xml` changed, give it a new `modified` date first: the console re-reads a descriptor only when that date differs. It is a date without a time, so two edits on one day need two dates.

To remove, first stop using any scan template in which the check is the only one enabled: once the check is gone, such a template scans with every check. Then delete the check's three files from the console folder and run `load content`. The console keeps the vulnerability but drops its check and solution. A distributed Scan Engine keeps running the copy it was sent, though the console discards its results: delete the same files from `plugins/java/1/CustomScanner/1/` under its installation directory and restart the engine.

## Add a check

- Name the three files after the vulnerability id: `<id>.xml` (descriptor), `<id>.vck` (check) and `<id>.sol` (solution). The console skips a descriptor whose file name is not its id.
- Start the id with `custom-` so that it cannot collide with one of Rapid7's.
- Validate the files against the schemas in `<install-dir>/plugins/xsd/` first. The console does not validate custom content when it loads it, and skips a file that does not parse.
- Rapid7's guide, linked above, describes the three formats.
