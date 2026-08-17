Both systems have 8 vCPUs and 32 gigs of RAM. Ran k6 against a random list of production URLs.

## DSpace 8

```


         /\      Grafana   /‾‾/
    /\  /  \     |\  __   /  /
   /  \/    \    | |/ /  /   ‾‾\
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/


     execution: local
        script: loadtest.js
        output: -

     scenarios: (100.00%) 1 scenario, 8 max VUs, 5m30s max duration (incl. graceful stop):
              * browse: 8 looping VUs for 5m0s (exec: browse, gracefulStop: 30s)



  █ THRESHOLDS

    checks
    ✓ 'rate>0.95' rate=96.92%


  █ TOTAL RESULTS

    checks_total.......: 552    1.782236/s
    checks_succeeded...: 96.92% 535 out of 552
    checks_failed......: 3.07%  17 out of 552

    ✗ status is 200
      ↳  96% — ✓ 266 / ✗ 10
    ✗ angular UI rendered
      ↳  97% — ✓ 269 / ✗ 7

    CUSTOM
    page_render_time...............: avg=7.58s    min=1.14s  med=7.85s    max=12.71s   p(90)=9.73s    p(95)=10.62s

    EXECUTION
    iteration_duration.............: avg=8.17s    min=1.68s  med=8.45s    max=13.12s   p(90)=10.31s   p(95)=11.2s
    iterations.....................: 276    0.891118/s
    vus............................: 1      min=0                   max=8
    vus_max........................: 8      min=8                   max=8

    NETWORK
    data_received..................: 379 kB 1.2 kB/s
    data_sent......................: 74 B   0.23892297821954747 B/s

    BROWSER
    browser_data_received..........: 1.3 GB 4.3 MB/s
    browser_data_sent..............: 10 MB  33 kB/s
    browser_http_req_duration......: avg=259.55ms min=3.8ms  med=173.89ms max=7.04s    p(90)=378.83ms p(95)=507.77ms
    browser_http_req_failed........: 5.21%  800 out of 15351

    WEB_VITALS
    browser_web_vital_cls..........: avg=0.324784 min=0      med=0.321078 max=0.741609 p(90)=0.539041 p(95)=0.620416
    browser_web_vital_fcp..........: avg=3.44s    min=204ms  med=3.21s    max=7.61s    p(90)=5.15s    p(95)=5.57s
    browser_web_vital_lcp..........: avg=5.47s    min=204ms  med=5.54s    max=10.43s   p(90)=7.32s    p(95)=8s
    browser_web_vital_ttfb.........: avg=3.04s    min=88.6ms med=2.8s     max=7.04s    p(90)=4.75s    p(95)=5.16s




running (5m09.7s), 0/8 VUs, 276 complete and 0 interrupted iterations
browse ✓ [======================================] 8 VUs  5m0s
```

## DSpace 9

```
## k6, DS9, uss-lib-sbprod2


         /\      Grafana   /‾‾/
    /\  /  \     |\  __   /  /
   /  \/    \    | |/ /  /   ‾‾\
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/


     execution: local
        script: loadtest.js
        output: -

     scenarios: (100.00%) 1 scenario, 8 max VUs, 5m30s max duration (incl. graceful stop):
              * browse: 8 looping VUs for 5m0s (exec: browse, gracefulStop: 30s)



  █ THRESHOLDS

    checks
    ✗ 'rate>0.95' rate=89.09%


  █ TOTAL RESULTS

    checks_total.......: 596    1.92705/s
    checks_succeeded...: 89.09% 531 out of 596
    checks_failed......: 10.90% 65 out of 596

    ✗ status is 200
      ↳  88% — ✓ 265 / ✗ 33
    ✗ angular UI rendered
      ↳  89% — ✓ 266 / ✗ 32

    CUSTOM
    page_render_time...............: avg=6.73s    min=1.14s  med=7.44s    max=11.37s   p(90)=8.55s    p(95)=9.17s

    EXECUTION
    iteration_duration.............: avg=7.39s    min=1.77s  med=8.13s    max=11.79s   p(90)=9.17s    p(95)=9.84s
    iterations.....................: 298    0.963525/s
    vus............................: 2      min=0                   max=8
    vus_max........................: 8      min=8                   max=8

    NETWORK
    data_received..................: 426 kB 1.4 kB/s
    data_sent......................: 74 B   0.23926453715254964 B/s

    BROWSER
    browser_data_received..........: 1.5 GB 4.9 MB/s
    browser_data_sent..............: 11 MB  34 kB/s
    browser_http_req_duration......: avg=321.47ms min=2.92ms med=264.79ms max=4.13s    p(90)=567.78ms p(95)=746.3ms
    browser_http_req_failed........: 6.46%  1160 out of 17951

    WEB_VITALS
    browser_web_vital_cls..........: avg=0.301158 min=0      med=0.289093 max=1.005379 p(90)=0.539941 p(95)=0.666579
    browser_web_vital_fcp..........: avg=1.75s    min=204ms  med=1.73s    max=4.92s    p(90)=2.36s    p(95)=2.77s
    browser_web_vital_lcp..........: avg=3.8s     min=204ms  med=4.45s    max=7.46s    p(90)=5.78s    p(95)=6.2s
    browser_web_vital_ttfb.........: avg=1.15s    min=87.7ms med=1.09s    max=4.14s    p(90)=1.6s     p(95)=1.98s




running (5m09.3s), 0/8 VUs, 298 complete and 0 interrupted iterations
browse ✓ [======================================] 8 VUs  5m0s
```