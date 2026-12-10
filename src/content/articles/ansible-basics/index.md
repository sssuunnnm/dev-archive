---
title: Ansible 기초 — 에이전트 없이 서버 설정을 코드로 관리하기
description: Ansible의 구성 요소(Inventory, Playbook, Module, Role)와 멱등성, 기본 사용법을 예제로 정리한다
date: 2026-12-10
updated:
category: infra
technology: [ansible]
tags: [iac, configuration-management, automation]
type: study
status: evergreen
series:
projects:
related:
aliases:
draft: false
---

## 한 줄 요약

Ansible은 SSH로 접속해서 YAML로 적은 "원하는 상태"를 서버에 맞춰주는, 에이전트 없는(agentless) 구성 관리 도구다.

## 왜 (배경/문제 상황)

서버가 여러 대가 되면 패키지 설치, 설정 파일 배포, 서비스 재시작을 SSH로 일일이 반복하게 된다. 이 방식은 시간이 오래 걸리고, 서버마다 상태가 조금씩 달라지는 설정 드리프트(drift)가 생기며, 어떤 작업을 했는지 기록도 남지 않는다. Ansible은 이 작업을 YAML 파일(코드)로 남기고 여러 서버에 같은 결과를 보장하게 해준다.

## 본문

### 핵심 특징

| 특징 | 설명 |
|---|---|
| Agentless | 대상 서버에 별도 프로그램을 설치하지 않는다. SSH(Windows는 WinRM)와 Python만 있으면 된다 |
| Push 방식 | 제어 노드(control node)가 대상 서버(managed node)로 작업을 밀어 넣는다 |
| 선언적 + 멱등성 | "nginx가 설치되어 있어야 한다"처럼 상태를 기술하고, 이미 만족하면 아무것도 바꾸지 않는다 |
| YAML 기반 | 별도 DSL 없이 읽기 쉬운 YAML로 작성한다 |

멱등성(idempotency)은 같은 Playbook을 여러 번 실행해도 결과가 같다는 뜻이다. 셸 스크립트의 `apt install`을 반복 실행하는 것과 달리, 모듈이 현재 상태를 먼저 확인하고 필요한 경우에만 변경한다.

### 구성 요소

같은 구조를 구성 요소별로 눌러보면, 각 요소가 어느 단계에서 무슨 역할을 하는지 확인할 수 있다.

<div class="ansarch">
<style>
.ansarch {
  --ink: #1c1917; --sub: #6b7280; --line: #e5e7eb; --card: #fafafa; --card2: #f4f4f5; --accent: #466b8f;
  font-family: 'Pretendard', system-ui, sans-serif; font-size: 14px; line-height: 1.6; color: var(--ink);
  border: 1px solid var(--line); border-radius: 16px; padding: 20px; background: var(--card); margin: 24px 0;
}
.dark .ansarch { --ink: #e5e7eb; --sub: #9ca3af; --line: #374151; --card: #18181b; --card2: #27272a; --accent: #8fadc7; }
.ansarch .stage { display: flex; align-items: stretch; gap: 12px; margin-bottom: 14px; }
.ansarch .ctrl { flex: 1.2; border: 1px solid var(--line); border-radius: 12px; padding: 12px; background: var(--card2); }
.ansarch .ctrl .title { font-weight: 700; font-size: 13px; text-align: center; margin-bottom: 8px; }
.ansarch .item {
  display: block; width: 100%; text-align: left; margin-bottom: 6px; background: var(--card); color: var(--ink);
  border: 2px solid var(--line); border-radius: 8px; padding: 7px 10px; font-family: inherit; font-size: 13px; cursor: pointer; transition: all 0.15s;
}
.ansarch .item:last-child { margin-bottom: 0; }
.ansarch .item b { display: block; }
.ansarch .item span { font-size: 11.5px; color: var(--sub); }
.ansarch .item[aria-pressed="true"] { border-color: var(--accent); background: color-mix(in srgb, var(--accent) 12%, var(--card)); }
.ansarch .link { display: flex; flex-direction: column; align-items: center; justify-content: center; min-width: 64px; color: var(--sub); font-size: 11.5px; text-align: center; }
.ansarch .link .arrow { font-size: 22px; color: var(--accent); line-height: 1; }
.ansarch .link b { color: var(--ink); font-size: 13px; }
.ansarch .nodes { flex: 1; display: flex; flex-direction: column; gap: 8px; }
.ansarch .node { flex: 1; border: 2px solid var(--line); border-radius: 10px; padding: 8px 10px; background: var(--card2); text-align: center; transition: all 0.15s; }
.ansarch .node b { display: block; font-size: 13px; }
.ansarch .node span { font-size: 11.5px; color: var(--sub); }
.ansarch .node.on { border-color: var(--accent); background: color-mix(in srgb, var(--accent) 12%, var(--card)); }
.ansarch .node.off { opacity: 0.4; }
.ansarch .desc { border-radius: 8px; padding: 10px 12px; background: var(--card2); font-size: 13px; }
.ansarch .desc b { color: var(--accent); }
@media (max-width: 560px) { .ansarch .stage { flex-direction: column; } .ansarch .link .arrow { transform: rotate(90deg); } }
</style>
<div class="stage">
  <div class="ctrl">
    <div class="title">제어 노드 (Control Node)</div>
    <button class="item" data-k="inventory" aria-pressed="true"><b>Inventory</b><span>어떤 서버를 대상으로 할지</span></button>
    <button class="item" data-k="playbook" aria-pressed="false"><b>Playbook (Play → Task)</b><span>무엇을 할지, YAML로 기술</span></button>
    <button class="item" data-k="module" aria-pressed="false"><b>Module</b><span>apt, copy, template, service ...</span></button>
    <button class="item" data-k="role" aria-pressed="false"><b>Role</b><span>Playbook을 재사용 단위로 묶음</span></button>
  </div>
  <div class="link"><div class="arrow">→</div><b>SSH</b><div>에이전트 없음</div></div>
  <div class="nodes">
    <div class="node" data-n="web1"><b>web1</b><span></span></div>
    <div class="node" data-n="web2"><b>web2</b><span></span></div>
    <div class="node" data-n="db1"><b>db1</b><span></span></div>
  </div>
</div>
<div class="desc" aria-live="polite"></div>
</div>

<script>
(function () {
  const root = document.currentScript.previousElementSibling;
  if (!root || !root.classList.contains('ansarch')) return;
  const items = root.querySelectorAll('.item');
  const nodes = root.querySelectorAll('.node');
  const descEl = root.querySelector('.desc');
  const data = {
    inventory: { on: ['web1', 'web2', 'db1'], note: '대상 후보', desc: '<b>Inventory</b> — 접속 대상 서버 목록이다. <code>web</code>, <code>db</code>처럼 그룹으로 묶고, Playbook의 <code>hosts</code>가 이 그룹을 가리킨다.' },
    playbook: { on: ['web1', 'web2'], note: 'hosts: web', desc: '<b>Playbook</b> — <code>hosts: web</code>처럼 대상 그룹을 정하고, 그 서버들에 수행할 Task를 순서대로 적는다. 이 예시에서는 <code>web</code> 그룹만 대상이 된다.' },
    module: { on: ['web1', 'web2'], note: '모듈 실행', desc: '<b>Module</b> — Task가 호출하는 실제 기능이다. 제어 노드가 모듈을 대상 서버에 임시로 전송해 실행하고 결과를 돌려받으므로, 서버에 에이전트를 설치할 필요가 없다.' },
    role: { on: ['web1', 'web2'], note: 'role: nginx', desc: '<b>Role</b> — <code>tasks/</code>, <code>handlers/</code>, <code>templates/</code> 등으로 나눈 재사용 단위다. 같은 Role을 여러 Playbook, 여러 그룹에 그대로 적용할 수 있다.' }
  };
  function select(k) {
    const d = data[k];
    items.forEach((b) => b.setAttribute('aria-pressed', String(b.dataset.k === k)));
    nodes.forEach((n) => {
      const on = d.on.includes(n.dataset.n);
      n.classList.toggle('on', on);
      n.classList.toggle('off', !on);
      n.querySelector('span').textContent = on ? d.note : '대상 아님';
    });
    descEl.innerHTML = d.desc;
  }
  items.forEach((b) => b.addEventListener('click', () => select(b.dataset.k)));
  select('inventory');
})();
</script>

- **Inventory**: 대상 서버 목록. 그룹으로 묶어서 `web`, `db`처럼 지정한다.
- **Playbook**: 대상 그룹(`hosts`)에 수행할 Task를 순서대로 적은 YAML 파일.
- **Module**: Task 하나가 호출하는 실제 기능. `apt`, `copy`, `template`, `service`, `user` 등이 있다.
- **Handler**: 변경이 발생했을 때만 실행되는 Task (예: 설정 파일이 바뀌었을 때만 서비스 재시작).
- **Variables / Facts**: 변수와, 대상 서버에서 자동 수집한 정보(OS, IP 등).
- **Role**: `tasks/`, `handlers/`, `templates/`, `vars/` 등으로 나눈 재사용 단위.

## 예제

### Inventory

```ini
# inventory.ini
[web]
web1 ansible_host=192.168.0.11
web2 ansible_host=192.168.0.12

[db]
db1 ansible_host=192.168.0.21

[all:vars]
ansible_user=ubuntu
```

### Ad-hoc 명령

Playbook 없이 모듈 하나만 바로 실행할 때 쓴다.

```bash
# 모든 서버 연결 확인
ansible all -i inventory.ini -m ping

# web 그룹에서 명령 실행
ansible web -i inventory.ini -m command -a "uptime"

# web 그룹에 패키지 설치 (sudo 권한 상승)
ansible web -i inventory.ini -m apt -a "name=nginx state=present" --become
```

### Playbook

```yaml
# site.yml
- name: Nginx 설치 및 설정
  hosts: web
  become: true
  vars:
    http_port: 80

  tasks:
    - name: nginx 설치
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: 설정 파일 배포
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: nginx 재시작

    - name: nginx 기동 및 부팅 시 자동 시작
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: nginx 재시작
      ansible.builtin.service:
        name: nginx
        state: restarted
```

Playbook의 `template` 모듈은 Playbook과 같은 위치의 `templates/` 폴더에서 `nginx.conf.j2`를 찾는다. 실행 전에 이 파일을 먼저 만들어둔다. `{{ http_port }}`는 Playbook의 `vars`에서 치환된다.

```bash
# Playbook 옆에 templates 폴더 생성
mkdir -p templates
```

```nginx
# templates/nginx.conf.j2
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen {{ http_port }};
        server_name _;
        root /var/www/html;
        index index.html;
    }
}
```

```text
.
├─ inventory.ini
├─ site.yml
└─ templates/
   └─ nginx.conf.j2
```

```bash
# 문법 검사
ansible-playbook -i inventory.ini site.yml --syntax-check

# 실제 변경 없이 무엇이 바뀔지만 확인 (dry run)
ansible-playbook -i inventory.ini site.yml --check --diff

# 실행
ansible-playbook -i inventory.ini site.yml
```

실행 결과의 상태 표시로 멱등성을 확인할 수 있다. 처음 실행하면 `changed`, 두 번째부터는 변경이 없으니 `ok`로 나온다.

실행 상황을 바꿔가며 Task 결과와 Handler 실행 여부를 확인해보면 멱등성이 더 분명해진다.

<div class="ansidem">
<style>
.ansidem {
  --ink: #1c1917; --sub: #6b7280; --line: #e5e7eb; --card: #fafafa; --card2: #f4f4f5; --accent: #466b8f;
  --ok: #4d7c5b; --chg: #b7791f; --skip: #6b7280;
  font-family: 'Pretendard', system-ui, sans-serif; font-size: 14px; line-height: 1.6; color: var(--ink);
  border: 1px solid var(--line); border-radius: 16px; padding: 20px; background: var(--card); margin: 24px 0;
}
.dark .ansidem { --ink: #e5e7eb; --sub: #9ca3af; --line: #374151; --card: #18181b; --card2: #27272a; --accent: #8fadc7; --ok: #86c19a; --chg: #e0b45a; --skip: #9ca3af; }
.ansidem .toggle { display: flex; gap: 8px; margin-bottom: 14px; flex-wrap: wrap; }
.ansidem .togbtn {
  flex: 1; min-width: 130px; background: var(--card2); color: var(--ink); border: 1px solid var(--line); border-radius: 8px;
  padding: 9px 12px; font-family: inherit; font-weight: 700; font-size: 13px; cursor: pointer;
}
.ansidem .togbtn[aria-pressed="true"] { background: var(--accent); color: var(--card); border-color: var(--accent); }
.ansidem .row { display: flex; align-items: center; justify-content: space-between; gap: 10px; border: 2px solid var(--line); border-radius: 8px; padding: 8px 12px; margin-bottom: 8px; background: var(--card2); transition: all 0.15s; }
.ansidem .row .name { font-size: 13px; }
.ansidem .row .name small { display: block; color: var(--sub); font-size: 11.5px; }
.ansidem .badge { font-family: monospace; font-size: 12px; font-weight: 700; border-radius: 6px; padding: 2px 10px; border: 1px solid currentColor; white-space: nowrap; }
.ansidem .badge.ok { color: var(--ok); }
.ansidem .badge.changed { color: var(--chg); }
.ansidem .badge.notrun { color: var(--skip); }
.ansidem .row.changed { border-color: var(--chg); }
.ansidem .row.notrun { opacity: 0.45; }
.ansidem .recap { border-radius: 8px; padding: 10px 12px; background: var(--card2); font-size: 13px; margin-top: 12px; }
.ansidem .recap code { font-size: 12.5px; }
</style>
<div class="toggle">
  <button class="togbtn" data-s="first" aria-pressed="true">1회차 (처음 실행)</button>
  <button class="togbtn" data-s="second" aria-pressed="false">2회차 (그대로 재실행)</button>
  <button class="togbtn" data-s="edit" aria-pressed="false">설정 파일만 수정 후 실행</button>
</div>
<div class="rows"></div>
<div class="recap" aria-live="polite"></div>
</div>

<script>
(function () {
  const root = document.currentScript.previousElementSibling;
  if (!root || !root.classList.contains('ansidem')) return;
  const btns = root.querySelectorAll('.togbtn');
  const rowsEl = root.querySelector('.rows');
  const recapEl = root.querySelector('.recap');
  const tasks = [
    { name: 'nginx 설치', sub: 'ansible.builtin.apt' },
    { name: '설정 파일 배포', sub: 'ansible.builtin.template (notify: nginx 재시작)' },
    { name: 'nginx 기동 및 자동 시작', sub: 'ansible.builtin.service' },
    { name: 'nginx 재시작', sub: 'handler — notify 된 경우에만 실행' }
  ];
  const scenes = {
    first: { st: ['changed', 'changed', 'changed', 'changed'], msg: '처음에는 서버 상태가 Playbook과 달라서 모든 Task가 <b>changed</b>이고, 설정 파일이 바뀌었으니 Handler도 실행된다.' },
    second: { st: ['ok', 'ok', 'ok', 'notrun'], msg: '이미 원하는 상태라서 전부 <b>ok</b>이고, 변경이 없으니 notify 되지 않은 Handler는 <b>미실행</b> 상태로 남는다 (멱등성).' },
    edit: { st: ['ok', 'changed', 'ok', 'changed'], msg: '바뀐 부분(설정 파일)만 <b>changed</b>로 처리되고, 그 변경 때문에 notify 된 Handler만 실행된다.' }
  };
  function recapText(st) {
    const c = (k) => st.filter((x) => x === k).length;
    // Ansible recap의 ok는 changed도 포함한다. notify 되지 않은 Handler는 실행 대상이 아니라 집계하지 않는다.
    return '<code>ok=' + (c('ok') + c('changed')) + ' changed=' + c('changed') + '</code>';
  }
  function select(key) {
    const sc = scenes[key];
    btns.forEach((b) => b.setAttribute('aria-pressed', String(b.dataset.s === key)));
    rowsEl.innerHTML = tasks.map((t, i) => `
      <div class="row ${sc.st[i]}">
        <div class="name">${t.name}<small>${t.sub}</small></div>
        <span class="badge ${sc.st[i]}">${sc.st[i] === 'notrun' ? '미실행' : sc.st[i]}</span>
      </div>`).join('');
    recapEl.innerHTML = recapText(sc.st) + '<br>' + sc.msg;
  }
  btns.forEach((b) => b.addEventListener('click', () => select(b.dataset.s)));
  select('first');
})();
</script>

### Role 구조

위 Playbook의 `tasks`, `handlers`, `templates`를 아래처럼 파일로 나눠 담은 구조다. `tasks/main.yml`에는 Task 목록을, `handlers/main.yml`에는 Handler를, `templates/`에는 `nginx.conf.j2`를 그대로 옮긴다.

```text
roles/
└─ nginx/
   ├─ tasks/main.yml
   ├─ handlers/main.yml
   ├─ templates/nginx.conf.j2
   ├─ defaults/main.yml   # 덮어쓰기 쉬운 기본 변수
   └─ vars/main.yml
```

```yaml
# site.yml
- hosts: web
  become: true
  roles:
    - nginx
```

## 다른 도구와 비교

| 구분 | Ansible | Terraform | Chef / Puppet |
|---|---|---|---|
| 주 용도 | 서버 내부 설정, 배포 | 인프라 프로비저닝(서버, 네트워크 생성) | 서버 구성 관리 |
| 방식 | Push, Agentless | 선언적, State 파일 관리 | Pull, Agent 필요 |
| 언어 | YAML | HCL | Ruby DSL / 자체 DSL |

Terraform으로 서버를 만들고 Ansible로 그 서버를 설정하는 식으로 함께 쓰는 경우가 많다. Docker가 이미지 안에 설정을 굳히는 방식이라면, Ansible은 이미 떠 있는 서버(VM, 베어메탈)의 상태를 맞추는 데 더 적합하다.

## 주의사항

- `command`, `shell` 모듈은 멱등성을 보장하지 않는다. 전용 모듈(`apt`, `copy` 등)이 있으면 그것을 우선 쓰고, 부득이하게 쓸 때는 `creates`, `when`, `changed_when`으로 조건을 건다.
- 비밀번호, 키 같은 민감 정보는 평문으로 두지 않고 `ansible-vault`로 암호화한다.
- 실서버에 적용하기 전에 `--check --diff`로 변경 내용을 먼저 확인한다.
- 모듈 이름은 가능하면 FQCN(`ansible.builtin.apt`)으로 적어 다른 컬렉션과의 충돌을 피한다.
- 대상 서버에는 SSH 접속 가능한 계정, 그리고 Python이 필요하다.

## 참고자료

- [Ansible 공식 문서](https://docs.ansible.com/ansible/latest/)
- [Ansible Playbook 가이드](https://docs.ansible.com/ansible/latest/playbook_guide/index.html)
