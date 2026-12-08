# คู่มืออัปเดต LibreLane เป็น 3.0.9

คู่มือนี้กำหนดให้ LibreLane repository เดิมอยู่ที่:

```text
~/eda/librelane
```

LibreLane 3.0.9 เป็น stable release โดย commit ของ release คือ `4eccba3` การเปลี่ยนแปลงสำคัญคือแก้ไขการใช้ตัวแปร KLayout จาก `KLAYOUT_*_OPTIONS` เป็น `KLAYOUT_*_DEFINES` [LibreLane 3.0.9 Release](https://github.com/librelane/librelane/releases/tag/3.0.9)

แนวทางที่แนะนำคืออัปเดต repository เดิมโดยสร้าง branch สำหรับเวอร์ชัน `3.0.9` ทำให้สามารถย้อนกลับไปใช้เวอร์ชันเดิมได้ง่าย

---

## 1. ออกจาก LibreLane Nix shell

หาก prompt แสดงลักษณะดังนี้:

```text
[nix-shell:~/eda/librelane]$
```

ให้ออกจาก `nix-shell` ก่อน:

```bash
exit
```

จากนั้นเข้า repository:

```bash
cd ~/eda/librelane
```

ยืนยันตำแหน่ง:

```bash
pwd
```

ผลลัพธ์ควรเป็น:

```text
/home/<username>/eda/librelane
```

---

## 2. ตรวจสอบเวอร์ชัน LibreLane ปัจจุบัน

ตรวจสอบ Git tag และ commit:

```bash
cd ~/eda/librelane

git describe --tags --always
git rev-parse --short HEAD
git branch --show-current
```

ตรวจสอบเวอร์ชันผ่าน Nix environment:

```bash
nix-shell --run 'librelane --version'
```

ตัวอย่างผลลัพธ์ก่อนอัปเดต:

```text
LibreLane 3.0.3
```

ตรวจสอบตำแหน่ง executable ด้วย:

```bash
nix-shell --run 'which librelane'
```

ตำแหน่งควรชี้ไปยัง Nix store เช่น:

```text
/nix/store/...-librelane-3.0.3/bin/librelane
```

---

## 3. ตรวจสอบสถานะ repository

ก่อนอัปเดตต้องตรวจสอบว่า repository มีไฟล์ที่แก้ไขอยู่หรือไม่:

```bash
cd ~/eda/librelane
git status
```

ถ้า repository สะอาด จะปรากฏ:

```text
nothing to commit, working tree clean
```

สามารถดำเนินการอัปเดตต่อได้

ถ้ามีไฟล์ถูกแก้ไข จะเห็นลักษณะดังนี้:

```text
Changes not staged for commit:
  modified: shell.nix
  modified: ...
```

หรือ:

```text
Untracked files:
  ...
```

อย่า checkout เวอร์ชันใหม่จนกว่าจะสำรองการแก้ไขเหล่านี้แล้ว

---

## 4. สำรอง local modifications

หาก `git status` พบไฟล์ที่ถูกแก้ไข ให้สร้าง patch:

```bash
cd ~/eda/librelane

mkdir -p ~/eda/librelane-backup
git diff > ~/eda/librelane-backup/local-changes.patch
git diff --cached > ~/eda/librelane-backup/staged-changes.patch
git status --short > ~/eda/librelane-backup/git-status.txt
```

ไฟล์ untracked จะไม่ถูกรวมอยู่ใน patch จึงต้องตรวจสอบ:

```bash
git ls-files --others --exclude-standard
```

หากเป็นไฟล์สำคัญ ควรคัดลอกออกจาก repository ก่อน

ตรวจสอบไฟล์สำรอง:

```bash
ls -lh ~/eda/librelane-backup
```

อีกทางเลือกหนึ่งคือ commit การแก้ไขไว้ใน local branch:

```bash
git switch -c local-before-3.0.9
git add -A
git commit -m "Save local changes before LibreLane 3.0.9 update"
```

วิธี commit เหมาะกว่า `git stash` สำหรับการแก้ไขที่ต้องการเก็บระยะยาว เพราะสามารถตรวจสอบและย้อนกลับได้ชัดเจน

---

## 5. บันทึกข้อมูลเวอร์ชันเดิม

สร้างรายงาน baseline ก่อนอัปเดต:

```bash
cd ~/eda/librelane

{
    date
    git describe --tags --always
    git rev-parse HEAD
    git status --short
    nix-shell --run 'librelane --version'
} | tee ~/eda/librelane-backup/version-before-update.txt
```

ตรวจสอบ:

```bash
cat ~/eda/librelane-backup/version-before-update.txt
```

ข้อมูลนี้ช่วยให้ทราบว่า repository เดิมใช้ LibreLane รุ่นและ commit ใด

---

## 6. ตรวจสอบ Git remote

แสดง remote repository:

```bash
cd ~/eda/librelane
git remote -v
```

ควรพบ `origin` ที่ชี้ไปยัง official repository:

```text
origin  https://github.com/librelane/librelane.git (fetch)
origin  https://github.com/librelane/librelane.git (push)
```

ถ้า URL ไม่ถูกต้อง สามารถกำหนดใหม่ด้วย:

```bash
git remote set-url origin https://github.com/librelane/librelane.git
```

ตรวจสอบอีกครั้ง:

```bash
git remote -v
```

---

## 7. ดาวน์โหลด tag 3.0.9

ดาวน์โหลดข้อมูลล่าสุดและ tag ทั้งหมด:

```bash
cd ~/eda/librelane
git fetch origin --tags --prune
```

ตรวจสอบว่ามี tag `3.0.9`:

```bash
git tag --list '3.0.9'
```

ผลลัพธ์ควรเป็น:

```text
3.0.9
```

ตรวจสอบ release commit:

```bash
git show --no-patch \
    --format='tag/object: %D%ncommit: %H%nsubject: %s' \
    3.0.9
```

ตรวจสอบ commit แบบสั้น:

```bash
git rev-parse --short 3.0.9
```

ค่าที่คาดหวังคือ:

```text
4eccba3
```

---

## 8. สร้าง branch สำหรับ LibreLane 3.0.9

ไม่แนะนำให้ใช้เพียง:

```bash
git checkout 3.0.9
```

เพราะจะอยู่ในสถานะ detached HEAD

ให้สร้าง local branch ที่อ้างอิง release `3.0.9`:

```bash
cd ~/eda/librelane
git switch --create release-3.0.9 3.0.9
```

หากเคยสร้าง branch นี้แล้ว Git จะแจ้งว่า branch มีอยู่ ให้ใช้:

```bash
git switch release-3.0.9
```

ตรวจสอบ branch:

```bash
git branch --show-current
```

ควรได้:

```text
release-3.0.9
```

ตรวจสอบ tag:

```bash
git describe --tags --always
```

ควรได้:

```text
3.0.9
```

ตรวจสอบ commit:

```bash
git rev-parse --short HEAD
```

ควรได้:

```text
4eccba3
```

---

## 9. เปิด LibreLane 3.0.9 environment

เข้า LibreLane repository:

```bash
cd ~/eda/librelane
nix-shell
```

Nix จะตรวจสอบ dependency จาก LibreLane 3.0.9 และดาวน์โหลด EDA packages ที่เปลี่ยนแปลงเพิ่มเติม

เมื่อเข้าสู่ shell แล้ว prompt ควรมีลักษณะ:

```text
[nix-shell:~/eda/librelane]$
```

ตรวจสอบเวอร์ชัน:

```bash
librelane --version
```

ผลลัพธ์ที่ต้องการ:

```text
LibreLane 3.0.9
```

ตรวจสอบ executable:

```bash
which librelane
```

ควรชี้ไปยัง Nix store:

```text
/nix/store/.../bin/librelane
```

ตรวจสอบ Python module:

```bash
python -c "import librelane; print(librelane.__version__)"
```

ผลลัพธ์ควรเป็น:

```text
3.0.9
```

---

## 10. รัน smoke test

ภายใน `nix-shell`:

```bash
cd ~/eda/librelane
librelane --smoke-test
```

Smoke test ใช้ตรวจสอบว่า:

* LibreLane CLI ทำงานได้
* Python dependencies พร้อมใช้งาน
* EDA executables หลักถูกโหลดจาก Nix
* LibreLane สามารถเริ่มต้น flow พื้นฐานได้
* Environment ไม่มี dependency ที่ขาดหาย

หาก smoke test ผ่าน ให้บันทึกข้อมูลเวอร์ชัน:

```bash
{
    date
    librelane --version
    which librelane
    python --version
    yosys -V
    openroad -version
} | tee ~/eda/librelane-backup/version-after-update.txt
```

หมายเหตุ: รูปแบบ option ของบาง EDA tools อาจแตกต่างกันตามเวอร์ชัน หากคำสั่งตรวจสอบเวอร์ชันของ tool ใดไม่รองรับ ไม่ได้หมายความว่า LibreLane ติดตั้งล้มเหลว ให้ยึด `librelane --smoke-test` เป็นการตรวจสอบหลัก

---

## 11. ทดสอบด้วย reference design

สร้างพื้นที่ทดสอบแยกจาก LibreLane repository:

```bash
mkdir -p ~/eda/librelane-tests/ll-3.0.9
cd ~/eda/librelane-tests/ll-3.0.9
```

ขณะที่ยังอยู่ใน `nix-shell` ให้รัน:

```bash
librelane --run-example spm
```

LibreLane จะสร้างตัวอย่าง design และดำเนิน RTL-to-GDSII flow

ตรวจสอบ run directory:

```bash
find . -maxdepth 3 -type d -name 'RUN_*'
```

ค้นหา error:

```bash
rg -n 'ERROR|FATAL|Traceback' . 2>/dev/null
```

ตรวจสอบไฟล์ GDS ที่ได้:

```bash
find . -type f \( -name '*.gds' -o -name '*.gdsii' \)
```

---

## 12. ใช้งาน LibreLane 3.0.9 กับโปรเจกต์จริง

สมมติว่าโปรเจกต์อยู่ที่:

```text
~/labs/my-asic-project
```

เริ่มต้น environment จาก repository ที่อัปเดตแล้ว:

```bash
cd ~/labs/my-asic-project
nix-shell ~/eda/librelane/shell.nix
```

ตรวจสอบเวอร์ชันทุกครั้งก่อนรัน:

```bash
librelane --version
```

ควรได้:

```text
LibreLane 3.0.9
```

รัน flow:

```bash
librelane config.yaml
```

กรณีใช้ PDK ที่ติดตั้งและจัดการแยกจาก LibreLane:

```bash
librelane --manual-pdk config.yaml
```

ตัวอย่างสำหรับ IHP SG13G2:

```bash
export PDK=ihp-sg13g2
export PDK_ROOT="$HOME/.ciel"

librelane --manual-pdk config.yaml
```

ทั้งนี้ต้องปรับ `PDK_ROOT` ให้ตรงกับตำแหน่ง PDK จริงของเครื่อง

---

## 13. ทดสอบเฉพาะ Synthesis ก่อนรันทั้ง flow

ไม่ควรรัน RTL-to-GDSII เต็มทันทีหลังอัปเดต ควรเริ่มจาก configuration validation และ synthesis

ตรวจสอบ config โดยรันถึงขั้นต้น:

```bash
librelane \
    --manual-pdk \
    --run-tag RUN_LL309_CHECK \
    --to Yosys.JsonHeader \
    config.yaml
```

จากนั้นรัน synthesis:

```bash
librelane \
    --manual-pdk \
    --run-tag RUN_LL309_SYNTH \
    --to Yosys.Synthesis \
    config.yaml
```

หาก PDK ไม่ต้องใช้ `--manual-pdk`:

```bash
librelane \
    --run-tag RUN_LL309_SYNTH \
    --to Yosys.Synthesis \
    config.yaml
```

ตรวจสอบ error และ warning:

```bash
rg -n \
    'ERROR|FATAL|Traceback|deprecated|Unknown key|unknown variable' \
    runs/RUN_LL309_SYNTH
```

ตรวจสอบว่า synthesis สร้าง netlist:

```bash
find runs/RUN_LL309_SYNTH \
    -type f \
    \( -name '*.nl.v' -o -name '*netlist*.v' -o -name '*.json' \)
```

---

## 14. ตรวจสอบ config ที่อาจได้รับผลกระทบ

LibreLane 3.0.9 แก้ไขการใช้ตัวแปร KLayout จาก:

```text
KLAYOUT_*_OPTIONS
```

เป็น:

```text
KLAYOUT_*_DEFINES
```

ค้นหาตัวแปรเหล่านี้ในโปรเจกต์:

```bash
cd ~/labs/my-asic-project

rg -n \
    'KLAYOUT_[A-Za-z0-9_]*_(OPTIONS|DEFINES)' \
    config.yaml config.json scripts . 2>/dev/null
```

หากพบตัวแปรที่ลงท้ายด้วย `_OPTIONS` อย่าเปลี่ยนชื่ออัตโนมัติทุกตัว เพราะต้องพิจารณาว่าตัวแปรนั้นเป็น:

* LibreLane configuration variable
* Custom environment variable
* ตัวแปรภายใน Tcl/Python script
* ตัวแปรของ KLayout step เฉพาะตัว

ควรตรวจสอบ warning จาก LibreLane 3.0.9 และเปรียบเทียบกับ [Changelog ของ LibreLane 3.0.9](https://github.com/librelane/librelane/blob/3.0.9/Changelog.md)

ค้นหาตัวแปร LibreLane เก่าที่อาจยังอยู่ใน project:

```bash
rg -n \
    'KLAYOUT_.*_OPTIONS|FP_PDN_RAILS_LAYER|SYNTH_MUX_MAP|SYNTH_MUX4_MAP' \
    config.yaml config.json scripts 2>/dev/null
```

---

## 15. รัน Regression RTL-to-GDSII

ใช้ run tag ใหม่เพื่อไม่เขียนทับผลจาก LibreLane รุ่นเดิม:

```bash
cd ~/labs/my-asic-project

librelane \
    --manual-pdk \
    --run-tag RUN_LL_3_0_9 \
    config.yaml
```

หรือหากไม่ได้ใช้ manual PDK:

```bash
librelane \
    --run-tag RUN_LL_3_0_9 \
    config.yaml
```

หลังจบ flow ตรวจสอบ:

```bash
rg -n \
    'ERROR|FATAL|Traceback|unrouted|violation' \
    runs/RUN_LL_3_0_9
```

ค้นหา metrics:

```bash
find runs/RUN_LL_3_0_9 \
    -type f \
    \( -name 'metrics*.json' -o -name 'metrics*.csv' \)
```

ค้นหา final outputs:

```bash
find runs/RUN_LL_3_0_9/final \
    -type f 2>/dev/null
```

ควรเปรียบเทียบกับผลจาก LibreLane รุ่นเดิมอย่างน้อยดังนี้:

| ขั้นตอน   | รายการเปรียบเทียบ                 |
| --------- | --------------------------------- |
| Synthesis | Cell count, chip area, warnings   |
| Floorplan | Die area, core area, utilization  |
| Placement | Congestion, density, overflow     |
| CTS       | Clock skew, latency, buffer count |
| Routing   | Unrouted nets, DRC, wire length   |
| Timing    | Setup WNS/TNS และ hold WNS/TNS    |
| Signoff   | KLayout DRC, LVS และ antenna      |
| Final     | DEF, GDS, netlist, SPEF และ SDF   |

---

## 16. ปรับ Makefile ให้ใช้ LibreLane 3.0.9

ตัวอย่าง Makefile สำหรับกำหนด repository อย่างชัดเจน:

```makefile
LIBRELANE_DIR ?= $(HOME)/eda/librelane
CONFIG        ?= config.yaml
RUN_TAG       ?= RUN_LL_3_0_9

.PHONY: version smoke shell validate synth run

version:
	nix-shell $(LIBRELANE_DIR)/shell.nix --run \
		'librelane --version'

smoke:
	nix-shell $(LIBRELANE_DIR)/shell.nix --run \
		'librelane --smoke-test'

shell:
	nix-shell $(LIBRELANE_DIR)/shell.nix

validate:
	nix-shell $(LIBRELANE_DIR)/shell.nix --run \
		'librelane --manual-pdk \
		--run-tag $(RUN_TAG)_CHECK \
		--to Yosys.JsonHeader \
		$(CONFIG)'

synth:
	nix-shell $(LIBRELANE_DIR)/shell.nix --run \
		'librelane --manual-pdk \
		--run-tag $(RUN_TAG)_SYNTH \
		--to Yosys.Synthesis \
		$(CONFIG)'

run:
	nix-shell $(LIBRELANE_DIR)/shell.nix --run \
		'librelane --manual-pdk \
		--run-tag $(RUN_TAG) \
		$(CONFIG)'
```

ตรวจสอบเวอร์ชัน:

```bash
make version
```

รัน smoke test:

```bash
make smoke
```

รัน synthesis:

```bash
make synth
```

รัน RTL-to-GDSII เต็ม:

```bash
make run
```

หากโปรเจกต์ไม่ใช้ manual PDK ให้เอา `--manual-pdk` ออกจาก Makefile

---

## 17. เพิ่มคำสั่งตรวจสอบเวอร์ชันอัตโนมัติ

เพื่อป้องกันการรันด้วย LibreLane ผิดเวอร์ชัน สามารถเพิ่ม target ต่อไปนี้ใน Makefile:

```makefile
EXPECTED_LIBRELANE_VERSION := 3.0.9

.PHONY: check-version

check-version:
	@version=$$(nix-shell $(LIBRELANE_DIR)/shell.nix --run \
		'librelane --version' 2>/dev/null); \
	echo "$$version"; \
	echo "$$version" | grep -q "$(EXPECTED_LIBRELANE_VERSION)" || { \
		echo "ERROR: LibreLane $(EXPECTED_LIBRELANE_VERSION) required"; \
		exit 1; \
	}
```

จากนั้นให้ `synth` และ `run` ตรวจสอบเวอร์ชันก่อน:

```makefile
synth: check-version
	nix-shell $(LIBRELANE_DIR)/shell.nix --run \
		'librelane --manual-pdk \
		--run-tag $(RUN_TAG)_SYNTH \
		--to Yosys.Synthesis \
		$(CONFIG)'

run: check-version
	nix-shell $(LIBRELANE_DIR)/shell.nix --run \
		'librelane --manual-pdk \
		--run-tag $(RUN_TAG) \
		$(CONFIG)'
```

---

## 18. วิธี rollback ไปยังเวอร์ชันเดิม

ออกจาก `nix-shell`:

```bash
exit
```

เข้า repository:

```bash
cd ~/eda/librelane
```

ตรวจสอบ branch และ tag ที่มี:

```bash
git branch
git tag --list '3.0.*'
```

หาก branch เดิมคือ `main`:

```bash
git switch main
```

ตรวจสอบ:

```bash
git describe --tags --always
```

จากนั้นเปิด environment ใหม่:

```bash
nix-shell
librelane --version
```

ถ้าต้องการย้อนกลับไปยัง `3.0.3` โดยตรง ให้สร้าง branch:

```bash
exit
cd ~/eda/librelane

git switch --create release-3.0.3 3.0.3
nix-shell
librelane --version
```

การเปลี่ยน branch ขณะยังอยู่ใน `nix-shell` ไม่ได้เปลี่ยน environment ที่กำลังทำงานอยู่ทันที จึงต้องออกจาก shell แล้วเรียก `nix-shell` ใหม่ทุกครั้ง

---

## 19. Troubleshooting

### ปัญหา: `git switch` แจ้งว่าไฟล์จะถูกเขียนทับ

ตัวอย่าง:

```text
Your local changes to the following files would be overwritten
```

สาเหตุคือ repository มี local modifications ให้ตรวจสอบ:

```bash
git status --short
git diff
```

ควร commit หรือสำรองการแก้ไขก่อน ห้ามใช้ `git reset --hard` หากยังไม่แน่ใจว่าไฟล์เหล่านั้นไม่สำคัญ

### ปัญหา: `librelane --version` ยังเป็นรุ่นเดิม

ตรวจสอบ:

```bash
pwd
git describe --tags --always
which librelane
type -a librelane
```

ออกจาก shell เดิม:

```bash
exit
```

แล้วเปิดใหม่จาก repository ที่ถูกต้อง:

```bash
cd ~/eda/librelane
nix-shell
librelane --version
```

### ปัญหา: เรียก LibreLane จาก pip แทน Nix

ตรวจสอบ:

```bash
which librelane
python -c "import librelane; print(librelane.__file__)"
```

ถ้า executable ชี้ไปที่:

```text
~/.local/bin/librelane
```

แทน `/nix/store/...` แสดงว่ายังไม่ได้อยู่ใน LibreLane Nix environment หรือ `PATH` ถูกกำหนดทับ

ให้เปิด shell ใหม่:

```bash
cd ~/eda/librelane
nix-shell --pure
```

แล้วตรวจสอบ:

```bash
which librelane
librelane --version
```

### ปัญหา: Nix ดาวน์โหลดหรือ build ช้ามาก

ตรวจสอบ binary cache ใน `/etc/nix/nix.conf`:

```bash
rg \
    'extra-substituters|extra-trusted-public-keys|experimental-features' \
    /etc/nix/nix.conf
```

LibreLane แนะนำให้เปิดใช้ FOSSi Foundation binary cache และ Nix flakes [คำแนะนำสำหรับ Ubuntu/Linux](https://librelane.readthedocs.io/en/latest/installation/nix_installation/installation_linux.html)

ค่าที่เกี่ยวข้องคือ:

```text
extra-substituters = https://nix-cache.fossi-foundation.org
extra-trusted-public-keys = nix-cache.fossi-foundation.org:3+K59iFwXqKsL7BNu6Guy0v+uTlwsxYQxjspXzqLYQs=
extra-experimental-features = nix-command flakes
```

การแก้ `/etc/nix/nix.conf` ต้องใช้สิทธิ์ผู้ดูแลระบบ และควรทำตามเอกสาร Nix/LibreLane ของ installation ที่ใช้อยู่

---

## 20. Checklist หลังอัปเดต

```text
[ ] Repository อยู่ที่ ~/eda/librelane
[ ] สำรอง local modifications แล้ว
[ ] git fetch origin --tags --prune สำเร็จ
[ ] branch ปัจจุบันเป็น release-3.0.9
[ ] git describe แสดง 3.0.9
[ ] commit ขึ้นต้นด้วย 4eccba3
[ ] librelane --version แสดง 3.0.9
[ ] which librelane ชี้ไปยัง Nix store
[ ] librelane --smoke-test ผ่าน
[ ] Reference design ทำงานได้
[ ] PDK_ROOT และ PDK ถูกต้อง
[ ] config.yaml ไม่มี unknown/deprecated variables
[ ] ตรวจสอบ KLAYOUT_*_OPTIONS แล้ว
[ ] Synthesis regression ผ่าน
[ ] ใช้ run tag ใหม่ ไม่เขียนทับผลเดิม
[ ] Placement, CTS และ Routing ผ่าน
[ ] STA, DRC, LVS และ antenna ผ่าน
[ ] เปรียบเทียบ PPA กับ baseline เดิมแล้ว
[ ] บันทึก LibreLane commit และ PDK revision แล้ว
```

## ชุดคำสั่งสรุป

กรณี repository สะอาดและไม่มี local modifications สามารถใช้คำสั่งต่อไปนี้:

```bash
cd ~/eda/librelane

git status
git remote -v
git fetch origin --tags --prune

git rev-parse --short 3.0.9
git switch --create release-3.0.9 3.0.9

git describe --tags --always
git rev-parse --short HEAD

nix-shell
librelane --version
which librelane
librelane --smoke-test
```

ค่าที่ต้องยืนยันคือ:

```text
Tag:      3.0.9
Commit:   4eccba3
Version:  LibreLane 3.0.9
```

หลังจากนั้น โปรเจกต์ ASIC ทุกโปรเจกต์สามารถเรียก environment นี้ได้ด้วย:

```bash
cd ~/labs/<project-name>
nix-shell ~/eda/librelane/shell.nix
librelane --version
```
