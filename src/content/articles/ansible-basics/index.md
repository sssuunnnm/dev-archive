---
title: Ansible 기초 — 에이전트 없이 서버 설정을 코드로 관리하기
description: Ansible의 구성 요소(Inventory, Playbook, Module, Role)와 멱등성, 기본 사용법을 예제로 정리한다
date: 2026-12-09
updated:
category: infra
technology: [ansible, linux]
tags: [iac, configuration-management, automation]
type: study
status: evergreen
series:
projects:
related:
aliases:
draft: true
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

```text
제어 노드(Ansible 설치) --SSH--> 대상 서버 1, 2, 3 ...
        │
        ├─ Inventory   : 어떤 서버를 대상으로 할지
        ├─ Playbook    : 무엇을 할지 (Play → Task 목록)
        ├─ Module      : Task가 실제로 호출하는 기능 단위 (apt, copy, service ...)
        └─ Role        : Playbook을 재사용 가능한 폴더 구조로 묶은 것
```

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

```bash
# 문법 검사
ansible-playbook -i inventory.ini site.yml --syntax-check

# 실제 변경 없이 무엇이 바뀔지만 확인 (dry run)
ansible-playbook -i inventory.ini site.yml --check --diff

# 실행
ansible-playbook -i inventory.ini site.yml
```

실행 결과의 상태 표시로 멱등성을 확인할 수 있다. 처음 실행하면 `changed`, 두 번째부터는 변경이 없으니 `ok`로 나온다.

### Role 구조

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
