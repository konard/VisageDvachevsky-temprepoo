# E2E Instruction-Level perf Bundle

- Git SHA: `1164aebfc537a19b1902cfc1a30db24ef55be993`
- Captured at UTC: `2026-03-16T12:13:12.597964+00:00`
- perf: `perf version 6.18.12`
- wrk: `wrk debian/4.1.0-4+b1 [epoll] Copyright (C) 2012 Will Glozer
Usage: wrk <options> <url>                            
  Options:                                            
    -c, --connections <N>  Connections to keep open   
    -d, --duration    <T>  Duration of test           
    -t, --threads     <N>  Number of threads to use   
                                                      
    -s, --script      <S>  Load Lua script file       
    -H, --header      <H>  Add header to request      
        --latency          Print latency statistics   
        --timeout     <T>  Socket/request timeout     
    -v, --version          Print version details      
                                                      
  Numeric arguments may include a SI unit (1k, 1M, 1G)
  Time arguments may include a time unit (2s, 2m, 2h)`

## Scenarios

### compute-canonical

- Server binary: `build/bench-e2e/examples/codegen/compute_api/compute_api`
- perf stat: `compute-canonical/stat_pass/perf_stat.csv`
- perf report: `compute-canonical/record_pass/perf_report.txt`
- perf script: `compute-canonical/record_pass/perf_script.txt`
- annotate dir: `compute-canonical/record_pass/annotate`
- Hottest user-space symbols:
  - `tolower` (7.07%)
  - `0x00005637c6dfc89e` (2.64%)
  - `0x00005637c6e09376` (1.85%)
  - `0x00005637c6e0acbf` (1.59%)
  - `0x00005637c6e092e2` (1.52%)
  - `0x00005637c6e05433` (1.08%)
  - `0x00005637c6e0a2d1` (1.06%)
  - `0x00005637c6e092e0` (0.96%)
