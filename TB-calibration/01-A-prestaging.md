
15 December 2026

Part of step 1 (remake the data pclists), see `01-pclist-files.md`.

### Background

- The pclist jobs read the cosmic DDActivity1 artdaq files, so these need prestaging
- P4 first for testing and getting the workflow figured out
- Input definition (section 5 of 01): `artdaq_testbeam_detector_activity_period4_R21-07-27-testbeam-production.a`

### Working area

```
/exp/nova/app/users/ebannist/tb-recalib/
  setup.sh            # WORK, LOGS, definition names. Use: source setup.sh
  scripts/
  01-pclist/{checks,prestage,jobs,logs}
```

Run `source /exp/nova/app/users/ebannist/tb-recalib/setup.sh` to set the names
`$DEF_P4_ARTDAQ` is set in `setup.sh`

setup.sh contents:
```
# tb-recalib environment. Use: source setup.sh  (not ./setup.sh)                                                                                           
export WORK=/exp/nova/app/users/$USER/tb-recalib
export LOGS=$WORK/01-pclist

# Input artdaq definitions (cosmic DDActivity1), from 01-pclist-files.md section 5                                                                       
export DEF_P2_ARTDAQ=artdaq_testbeam_detector_activity_period2_R19-09-24-testbeam-production.f
export DEF_3A_ARTDAQ=artdaq_testbeam_detector_activity_epoch3a_R21-01-28-testbeam-production.a
export DEF_3B_ARTDAQ=artdaq_testbeam_detector_activity_epoch3b_R21-01-28-testbeam-production.a
export DEF_3C_ARTDAQ=artdaq_testbeam_detector_activity_epoch3c_R21-01-28-testbeam-production.a
export DEF_3D_ARTDAQ=artdaq_testbeam_detector_activity_epoch3d_R21-01-28-testbeam-production.a
export DEF_3E_ARTDAQ=artdaq_testbeam_detector_activity_epoch3e_R21-01-28-testbeam-production.a
export DEF_P4_ARTDAQ=artdaq_testbeam_detector_activity_period4_R21-07-27-testbeam-production.a

# Old pclist/pcliststop definitions (section 2), for comparing with the new outputs                                                                        
export DEF_P2_PCLIST=prod_pclist_R23-04-05-testbeam-production.a_testbeam_ddactivity1_period2_v1
export DEF_3A_PCLIST=prod_pclist_R23-04-05-testbeam-production.a_testbeam_ddactivity1_epoch3a_v1
export DEF_3B_PCLIST=prod_pclist_R23-04-05-testbeam-production.a_testbeam_ddactivity1_epoch3b_v1
export DEF_3C_PCLIST=prod_pclist_R23-04-05-testbeam-production.a_testbeam_ddactivity1_epoch3c_v1
export DEF_3D_PCLIST=pclist_testbeam_detector_activity_epoch3d_R21-01-28-testbeam-production.a
export DEF_3E_PCLIST=pclist_testbeam_detector_activity_epoch3e_R21-01-28-testbeam-production.a
export DEF_P4_PCLIST=prod_pclist_R23-04-05-testbeam-production.a_testbeam_ddactivity1_period4_v1

# pcliststop names: replace "pclist" with "pcliststop" in the names above
```

### 1. Size and cache state before prestaging

```
samweb list-files --summary "defname: $DEF_P4_ARTDAQ" | tee $LOGS/prestage/p4-summary-$(date +%F).txt
cache_state.py -d $DEF_P4_ARTDAQ | tee $LOGS/prestage/p4-cache-before-$(date +%F).txt
```

|||
| ---------- | ---------------------------------------------------- |
| Files      | 21,910 (same as definition count in 01 section 5)    |
| Total size | ~640 GB (~29 MB/file average) |
| Events     | 283,820,996                                          |
| Cached     | 19,031 (87%)                                         |
| Tape only  | 2,879 (13%), ~84 GB if average file size             |

### 2. Prestage

Run inside tmux on novagpvm06 (tmux started before entering the SL7 container so it survives a disconnect).

```
tmux new -s prestage-p4
# NOvA setup + SL7 container, then
source /exp/nova/app/users/$USER/tb-recalib/setup.sh
samweb prestage-dataset --defname=$DEF_P4_ARTDAQ 2>&1 | tee $LOGS/prestage/p4-prestage-$(date +%F).log
```

To detach: `ctrl+b` then `d`
Reattach: log in to novagpvm06, `tmux attach -t prestage-p4`

### 3. Progress checks

```
tail -f $LOGS/prestage/p4-prestage-*.log
ls -hlrt $LOGS/prestage/p4-prestage-*.log
wc -l $LOGS/prestage/p4-prestage-*.log
< wait a bit >
ls -hlrt $LOGS/prestage/p4-prestage-*.log
wc -l $LOGS/prestage/p4-prestage-*.log

cache_state.py -d $DEF_P4_ARTDAQ
```

### Run log

Log files stored at:
```
/exp/nova/app/users/ebannist/tb-recalib/01-pclist/
```

|Date|Host|tmux session|Log|Status|
|---|---|---|---|---|
|2026-12-15|novagpvm06|prestage-p4|prestage/p4-prestage-2026-12-15.log|complete|

### 4. After

```
cache_state.py -d $DEF_P4_ARTDAQ | tee $LOGS/prestage/p4-cache-after-$(date +%F).txt

cache_state.py -d artdaq_testbeam_detector_activity_period4_R21-07-27-testbeam-production.a

2879 out of 21910 files are not in dcache - this does not necessarily mean they are not cached! Checking those now...

2879/2879 [------------------------>] [0:00:05]
```

### Notes / to-do

- Re-run `cache_state.py` just before submitting the jobs
- Other periods: get `--summary` + `cache_state.py` for P2, 3a-3e before planning their prestages. Check the amount of files/storage is ok with prod convenors?
