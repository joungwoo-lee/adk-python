# Udocker 및 오프라인 Docker Compose 변환 시스템 분석

## Udocker 개요

### Udocker란?

**Udocker**는 루트 권한 없이 Docker 컨테이너를 실행할 수 있는 사용자 도구입니다. 
- 배치 시스템이나 인터랙티브 시스템에서 root 권한 없이 Docker 컨테이너 실행
- Docker 이미지를 pull하고, 컨테이너를 생성/실행/관리
- Docker Hub나 다른 레지스트리에서 이미지 다운로드 가능
- 오프라인 환경에서도 사전에 다운로드한 이미지 사용 가능

### 주요 특징

1. **Root 권한 불필요**: 일반 사용자 권한으로 실행 가능
2. **오프라인 지원**: 이미지를 미리 다운로드하여 오프라인 환경에서 사용
3. **Docker 호환성**: Docker 명령어와 유사한 인터페이스 제공
4. **다양한 실행 엔진**: 여러 실행 엔진 지원 (P1, P2, Fn, Runc 등)

### 기본 사용법

```bash
# Udocker 설치
pip install udocker

# 또는 직접 설치
curl https://raw.githubusercontent.com/indigo-dc/udocker/main/udocker.py > udocker
chmod +x udocker

# 이미지 pull
udocker pull ubuntu:20.04

# 컨테이너 생성
udocker create --name=mycontainer ubuntu:20.04

# 컨테이너 실행
udocker run mycontainer /bin/bash

# 컨테이너 목록 확인
udocker ps

# 이미지 목록 확인
udocker images
```

## Docker Compose를 Udocker로 변환하는 시스템

### 목적

제공된 저장소 (`jw-sandbox/sandbox/myprojects/offline_no_docker/offline_no_docker`)는 다음 목적을 가지고 있습니다:

1. **Docker Compose 파일 입력**: `docker-compose.yml` 파일을 입력으로 받음
2. **오프라인 환경 지원**: 인터넷 연결 없이도 시스템 구동
3. **Udocker 변환**: Docker Compose의 서비스들을 Udocker 컨테이너로 변환
4. **의존성 관리**: 서비스 간 네트워크, 볼륨, 환경 변수 등 의존성 처리

### 예상되는 주요 기능

#### 1. Docker Compose 파싱
- YAML 파일 파싱
- 서비스 정의 추출
- 네트워크, 볼륨, 환경 변수 등 설정 추출

#### 2. 이미지 다운로드 및 오프라인 준비
- 필요한 Docker 이미지 목록 추출
- 이미지를 Udocker 형식으로 변환
- 오프라인 배포를 위한 패키징

#### 3. Udocker 컨테이너 생성 및 실행
- 각 서비스를 Udocker 컨테이너로 변환
- 네트워크 설정 (호스트 네트워크 또는 포트 매핑)
- 볼륨 마운트 설정
- 환경 변수 주입

#### 4. 서비스 오케스트레이션
- 서비스 간 의존성 관리
- 시작 순서 제어
- 헬스체크 및 상태 모니터링

### 예상되는 코드 구조

```
offline_no_docker/
├── docker_compose_parser.py      # Docker Compose YAML 파싱
├── image_manager.py              # 이미지 다운로드 및 변환
├── udocker_converter.py          # Docker Compose → Udocker 변환
├── service_orchestrator.py       # 서비스 실행 및 관리
├── network_manager.py            # 네트워크 설정 관리
├── volume_manager.py             # 볼륨 관리
├── offline_packager.py           # 오프라인 배포 패키징
├── main.py                       # 메인 진입점
└── requirements.txt              # 의존성 목록
```

### 주요 변환 로직

#### Docker Compose 서비스 → Udocker 컨테이너

```python
# 예상되는 변환 로직
def convert_service_to_udocker(service_config):
    """
    Docker Compose 서비스를 Udocker 컨테이너로 변환
    
    Args:
        service_config: Docker Compose 서비스 설정 딕셔너리
    
    Returns:
        Udocker 실행 명령어 및 설정
    """
    # 1. 이미지 추출
    image = service_config.get('image')
    
    # 2. Udocker 이미지 pull (오프라인에서는 이미 존재)
    # udocker pull {image}
    
    # 3. 컨테이너 생성
    container_name = service_config.get('container_name', service_name)
    # udocker create --name={container_name} {image}
    
    # 4. 환경 변수 설정
    env_vars = service_config.get('environment', {})
    env_flags = ' '.join([f'-e {k}={v}' for k, v in env_vars.items()])
    
    # 5. 포트 매핑
    ports = service_config.get('ports', [])
    port_flags = ' '.join([f'-p {port}' for port in ports])
    
    # 6. 볼륨 마운트
    volumes = service_config.get('volumes', [])
    volume_flags = ' '.join([f'-v {vol}' for vol in volumes])
    
    # 7. 실행 명령어 조합
    command = service_config.get('command', '')
    
    return {
        'pull': f'udocker pull {image}',
        'create': f'udocker create --name={container_name} {image}',
        'run': f'udocker run {env_flags} {port_flags} {volume_flags} {container_name} {command}'
    }
```

#### 네트워크 처리

Docker Compose의 네트워크는 Udocker에서 다르게 처리해야 합니다:

1. **호스트 네트워크 모드**: `--net=host` 사용
2. **포트 매핑**: `-p host_port:container_port` 사용
3. **서비스 간 통신**: 호스트의 localhost를 통해 통신

#### 볼륨 처리

```python
def convert_volumes(volume_config):
    """
    Docker Compose 볼륨을 Udocker 마운트로 변환
    """
    # Named volume → 호스트 경로로 변환
    # Bind mount → 그대로 사용
    # Anonymous volume → 임시 디렉토리 생성
    pass
```

### 오프라인 배포 시나리오

1. **온라인 환경 (이미지 준비)**
   ```bash
   # Docker Compose 파일 분석
   python main.py analyze docker-compose.yml
   
   # 필요한 이미지 다운로드
   python main.py download-images docker-compose.yml --output ./images
   
   # Udocker 형식으로 변환
   python main.py convert docker-compose.yml --images-dir ./images
   ```

2. **오프라인 환경 (실행)**
   ```bash
   # 오프라인 패키지 압축 해제
   tar -xzf offline_package.tar.gz
   
   # Udocker로 시스템 실행
   python main.py run --offline --images-dir ./images
   ```

### 제한사항 및 고려사항

1. **네트워크 제한**
   - Docker Compose의 자동 DNS 해석 불가
   - 서비스 이름 대신 localhost 또는 IP 주소 사용 필요

2. **볼륨 관리**
   - Named volume의 자동 생성 불가
   - 수동으로 호스트 디렉토리 생성 필요

3. **의존성 순서**
   - `depends_on`을 수동으로 처리해야 함
   - 시작 순서를 스크립트로 제어

4. **헬스체크**
   - Docker Compose의 헬스체크 기능 제한적
   - 외부 스크립트로 모니터링 필요

### 사용 예시

```bash
# 1. Docker Compose 파일 준비
cat > docker-compose.yml << EOF
version: '3.8'
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
  app:
    image: python:3.9
    command: python -m http.server 8000
    ports:
      - "8000:8000"
    depends_on:
      - web
EOF

# 2. 변환 및 실행
python offline_no_docker/main.py \
  --compose-file docker-compose.yml \
  --offline \
  --images-dir ./offline_images
```

## 실제 구현 시 고려사항

### 1. Docker Compose 파싱 라이브러리

```python
# PyYAML을 사용한 Compose 파일 파싱
import yaml

def parse_compose_file(compose_file_path):
    """Docker Compose 파일 파싱"""
    with open(compose_file_path, 'r') as f:
        compose_data = yaml.safe_load(f)
    
    services = compose_data.get('services', {})
    networks = compose_data.get('networks', {})
    volumes = compose_data.get('volumes', {})
    
    return {
        'services': services,
        'networks': networks,
        'volumes': volumes,
        'version': compose_data.get('version', '3')
    }
```

### 2. 이미지 추출 및 다운로드

```python
def extract_images(services):
    """서비스에서 사용하는 이미지 목록 추출"""
    images = set()
    for service_name, service_config in services.items():
        if 'image' in service_config:
            images.add(service_config['image'])
        elif 'build' in service_config:
            # 빌드된 이미지는 별도 처리 필요
            pass
    return list(images)

def download_images_offline(images, output_dir):
    """이미지를 오프라인 사용을 위해 다운로드"""
    import subprocess
    import os
    
    os.makedirs(output_dir, exist_ok=True)
    
    for image in images:
        # Udocker로 이미지 pull
        subprocess.run(['udocker', 'pull', image], check=True)
        
        # 이미지 저장 (필요시)
        # udocker save 또는 export 사용
```

### 3. 서비스 변환 로직

```python
def convert_service(service_name, service_config, networks, volumes):
    """단일 서비스를 Udocker 실행 스크립트로 변환"""
    
    image = service_config.get('image')
    container_name = service_config.get('container_name', service_name)
    
    # 환경 변수 처리
    env_vars = service_config.get('environment', {})
    env_list = []
    if isinstance(env_vars, dict):
        env_list = [f'-e {k}={v}' for k, v in env_vars.items()]
    elif isinstance(env_vars, list):
        env_list = [f'-e {env}' for env in env_vars]
    
    # 포트 매핑 처리
    ports = service_config.get('ports', [])
    port_list = []
    for port in ports:
        if isinstance(port, str):
            # "8080:80" 형식
            port_list.append(f'-p {port}')
        elif isinstance(port, dict):
            # {published: 8080, target: 80} 형식
            port_list.append(f"-p {port.get('published')}:{port.get('target')}")
    
    # 볼륨 마운트 처리
    vol_list = []
    for volume in service_config.get('volumes', []):
        if isinstance(volume, str):
            vol_list.append(f'-v {volume}')
        elif isinstance(volume, dict):
            # {type: bind, source: ./data, target: /app/data} 형식
            source = volume.get('source', '')
            target = volume.get('target', '')
            vol_list.append(f'-v {source}:{target}')
    
    # 실행 명령어
    command = service_config.get('command', '')
    if isinstance(command, list):
        command = ' '.join(command)
    
    # 의존성 확인
    depends_on = service_config.get('depends_on', [])
    
    return {
        'name': container_name,
        'image': image,
        'pull_cmd': f'udocker pull {image}',
        'create_cmd': f'udocker create --name={container_name} {image}',
        'run_cmd': f'udocker run {" ".join(env_list)} {" ".join(port_list)} {" ".join(vol_list)} {container_name} {command}',
        'depends_on': depends_on,
        'restart': service_config.get('restart', 'no')
    }
```

### 4. 의존성 순서 처리

```python
def resolve_dependencies(services):
    """서비스 의존성을 기반으로 실행 순서 결정"""
    from collections import defaultdict, deque
    
    # 의존성 그래프 구성
    graph = defaultdict(list)
    in_degree = defaultdict(int)
    
    for service_name, service_config in services.items():
        depends_on = service_config.get('depends_on', [])
        in_degree[service_name] = len(depends_on)
        for dep in depends_on:
            graph[dep].append(service_name)
    
    # 위상 정렬 (Topological Sort)
    queue = deque([s for s in services.keys() if in_degree[s] == 0])
    execution_order = []
    
    while queue:
        service = queue.popleft()
        execution_order.append(service)
        
        for dependent in graph[service]:
            in_degree[dependent] -= 1
            if in_degree[dependent] == 0:
                queue.append(dependent)
    
    return execution_order
```

### 5. 실행 스크립트 생성

```python
def generate_run_script(converted_services, execution_order, output_file):
    """실행 스크립트 생성"""
    
    script_content = "#!/bin/bash\n\n"
    script_content += "# Udocker 기반 Docker Compose 변환 실행 스크립트\n"
    script_content += "set -e\n\n"
    
    # 이미지 pull
    script_content += "# 이미지 다운로드\n"
    images = set(s['image'] for s in converted_services.values())
    for image in images:
        script_content += f"echo 'Pulling {image}...'\n"
        script_content += f"udocker pull {image}\n\n"
    
    # 컨테이너 생성
    script_content += "# 컨테이너 생성\n"
    for service_name in execution_order:
        service = converted_services[service_name]
        script_content += f"echo 'Creating container {service[\"name\"]}...'\n"
        script_content += f"{service['create_cmd']}\n\n"
    
    # 컨테이너 실행
    script_content += "# 컨테이너 실행\n"
    for service_name in execution_order:
        service = converted_services[service_name]
        script_content += f"echo 'Starting {service[\"name\"]}...'\n"
        script_content += f"{service['run_cmd']} &\n\n"
    
    script_content += "echo 'All services started'\n"
    script_content += "wait\n"
    
    with open(output_file, 'w') as f:
        f.write(script_content)
    
    import os
    os.chmod(output_file, 0o755)
```

### 6. 오프라인 패키징

```python
def create_offline_package(compose_file, images_dir, output_package):
    """오프라인 배포 패키지 생성"""
    import tarfile
    import os
    
    with tarfile.open(output_package, 'w:gz') as tar:
        # Docker Compose 파일
        tar.add(compose_file, arcname='docker-compose.yml')
        
        # 이미지 디렉토리
        if os.path.exists(images_dir):
            tar.add(images_dir, arcname='images')
        
        # 실행 스크립트
        if os.path.exists('run_services.sh'):
            tar.add('run_services.sh', arcname='run_services.sh')
        
        # README
        readme_content = """# 오프라인 Udocker 패키지

이 패키지는 Docker Compose 파일을 Udocker로 변환한 것입니다.

사용법:
1. 압축 해제: tar -xzf package.tar.gz
2. Udocker 설치 확인
3. 실행: ./run_services.sh

주의사항:
- Udocker가 설치되어 있어야 합니다
- 필요한 볼륨 경로가 존재해야 합니다
"""
        with open('README.txt', 'w') as f:
            f.write(readme_content)
        tar.add('README.txt', arcname='README.txt')
```

## 결론

이 시스템은 Docker Compose 기반의 멀티 컨테이너 애플리케이션을 오프라인 환경에서 Udocker를 사용하여 실행할 수 있도록 변환하는 도구입니다. 

### 주요 목적:
- **루트 권한이 없는 환경에서의 실행**: Udocker는 root 권한 없이 컨테이너 실행 가능
- **인터넷 연결이 없는 오프라인 환경에서의 배포**: 이미지를 사전에 다운로드하여 패키징
- **Docker Compose의 편의성을 Udocker 환경으로 이식**: 기존 docker-compose.yml을 최대한 활용

### 주요 기능:
1. Docker Compose YAML 파일 파싱
2. 서비스 의존성 분석 및 실행 순서 결정
3. Docker 이미지를 Udocker 형식으로 변환
4. Udocker 실행 스크립트 자동 생성
5. 오프라인 배포 패키지 생성

### 제한사항:
- Docker Compose의 일부 고급 기능 미지원 (예: 자동 DNS, 네트워크 격리)
- 서비스 간 통신은 호스트 네트워크를 통해 이루어짐
- 볼륨 관리가 수동으로 처리되어야 함
