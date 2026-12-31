## Visual check

> **No comparison: the merge base does not start** (the demo exited before it was ready).

```text
files generated
  dist/sw.js
============================================================
INGEST_API_KEY is not configured. The ingest endpoint is DISABLED until a non-empty key is provided.
Set INGEST_API_KEY environment variable to a strong secret to enable sidecar ingestion.
============================================================
No DB_ENCRYPTION_KEY found. Database will store data in PLAINTEXT.
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt/scripts/demo/freeze_time.py", line 71, in <module>
    main(sys.argv[1:])
  File "/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt/scripts/demo/freeze_time.py", line 67, in main
    runpy.run_module(target, run_name="__main__", alter_sys=True)
  File "<frozen runpy>", line 226, in run_module
  File "<frozen runpy>", line 98, in _run_module_code
  File "<frozen runpy>", line 88, in _run_code
  File "/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt/scripts/demo/seed_demo.py", line 57, in <module>
    from app.services.window_closer import close_window, window_totals  # noqa: E402
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ImportError: cannot import name 'window_totals' from 'app.services.window_closer' (/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt/app/services/window_closer.py)
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt/scripts/demo/instance.py", line 506, in <module>
    main()
  File "/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt/scripts/demo/instance.py", line 492, in main
    demo = start_demo(keep=args.keep)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt/scripts/demo/instance.py", line 430, in start_demo
    subprocess.run(
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/subprocess.py", line 571, in run
    raise CalledProcessError(retcode, process.args,
subprocess.CalledProcessError: Command '['/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt/.venv/bin/python', '-m', 'scripts.demo.freeze_time', 'scripts.demo.seed_demo']' returned non-zero exit status 1.
[demo] building the SPA (webapp/dist)...
[demo] scratch dir /tmp/runway-demo-2471v1ks
[demo] clock fixed at 2026-10-15T10:00:00Z
[demo] seeding demo data...
make[1]: *** [Makefile:43: demo] Error 1
make[1]: Leaving directory '/home/runner/work/_temp/visual-kit-cache/visual-kit/runway-ai-usage-tracker-5a7ded29/c9e5bc2cf2c0a80e.wt'
```

72 shots (18 scenes) rendered from the working tree, none compared.

| Scene | Result | Where and what |
| --- | --- | --- |
| `dashboard-used-up` | new 4 of 4 | axe `label-content-name-mismatch` (serious): 6 nodes |
| `dashboard` | new 4 of 4 | axe `label-content-name-mismatch` (serious): 6 nodes |
| `fleet-safari-access-stale` | new 4 of 4 |  |
| `fleet-safari-access` | new 4 of 4 |  |
| `fleet-unassigned-usage` | new 4 of 4 | horizontal overflow (phone dark, phone light)<br>controls past the viewport edge: 3 (`a.flex`, `a.flex`, `a.flex`) (phone dark, phone light) |
| `fleet` | new 4 of 4 |  |
| `history-paged` | new 4 of 4 | axe `label-content-name-mismatch` (serious): 19 nodes |
| `history` | new 4 of 4 | axe `label-content-name-mismatch` (serious): 19 nodes |
| `insights` | new 4 of 4 |  |
| `provider-activity` | new 4 of 4 |  |
| `provider-ollama` | new 4 of 4 |  |
| `provider` | new 4 of 4 |  |
| `settings-api-keys-create` | new 4 of 4 |  |
| `settings-api-keys` | new 4 of 4 |  |
| `settings-claude-account-later` | new 4 of 4 |  |
| `settings-provider-account-menu` | new 4 of 4 | axe `region` (moderate): 1 nodes |
| `settings-system-load-error` | new 4 of 4 | console error: `Failed to load resource: the server responded with a status of 500 (Internal Server Error)` (desktop dark, desktop dark, desktop dark, desktop dark, desktop light, desktop light, desktop light, desktop light, phone dark, phone dark, phone dark, phone dark, phone light, phone light, phone light, phone light) |
| `settings` | new 4 of 4 |  |
