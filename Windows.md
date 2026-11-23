# Windows

## 재설치 백업
```cmd
1. 바탕화면
2. 라이브러리(Node.js, Maven)
3. 크롬 즐겨 찾기
```

## Microsoft .NET Framework 3.5
* https://learn.microsoft.com/ko-kr/windows-hardware/manufacture/desktop/deploy-net-framework-35-by-using-deployment-image-servicing-and-management--dism?view=windows-11
```cmd
DISM /Online /Enable-Feature /FeatureName:NetFx3 /All /LimitAccess /Source:d:\sources\sxs
  # 시디롬 드라이버가 d:\ 드라이브인 경우 (추천)

DISM /Online /Enable-Feature /FeatureName:NetFx3 /All
  # 온라인 설치
```

## 바이러스 검사 사이트 (파일 업로드)
* https://www.virustotal.com

## 노트북 펜소음 줄이기
```cmd
제어판 -> 전원 옵션 -> 균형 조정(권장) -> 설정 변경 -> 고급 전원 관리 옵션 설정 변경 ->
  프로세서 전원 관리 -> 최소 프로세서 상태 -> 1%
                    -> 시스템 냉각 정책 -> 수동
                    -> 최대 프로세서 상태 -> 99%
```
```cmd
게이밍 노트북 > 내장 그래픽 카드만 사용하고, 게이밍 그래픽 카드는 `디바이스 사용 안 함`
```

## 배터리 리포트 (사이클 수와 사용 내역을 볼 수 있다.)
```sh
관리자 권한 > cmd > powercfg /batteryreport
```

## 설정
### Window + 좌우 방향키 안 될때
```cmd
제어판 -> 접근성 센터 -> 보다 쉽게 작업에 집중할 수 있도록 설정 -> 창을 쉽게 관리 ->
  화면 가장자리로 이동할 때 창이 자동으로 배열되지 않도록 방지 -> 해제
```

### 프로세서 성능 강화 모드
```registry
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Power\PowerSettings\54533251-82be-4824-96c1-47b60b740d00\be337238-0d82-4146-a960-4f3749d470c7
Attributes -> 2

  프로세서 전원 관리 -> 프로세서 성능 강화 모드 -> 효율적으로 활성화됨
```

### 노트북 펜 컨트롤
https://github.com/hirschmann/nbfc
```cmd
Asus F5SR <- 선택
Target fan spped: 25%
```
* 노트북 쿨러는 쉽게 휠러를 분리 할 수 있다. 청소를 쉽게 할 수 있다.

## 크롬 인증서 오류
```regedit
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\SystemCertificates\AuthRoot
1 -> 0
```
* https://wuimer.tistory.com/entry/%ED%81%AC%EB%A1%AC-%EC%9D%B8%EC%A6%9D%EC%84%9C-%EC%98%A4%EB%A5%98-%EC%97%B0%EA%B2%B0%EC%9D%B4-%EB%B9%84%EA%B3%B5%EA%B0%9C%EB%A1%9C-%EC%84%A4%EC%A0%95%EB%90%98%EC%96%B4-%EC%9E%88%EC%A7%80-%EC%95%8A%EC%8A%B5%EB%8B%88%EB%8B%A4-%ED%95%B4%EA%B2%B0%EB%B2%95

### 사내 인증서 설치
```cmd
1. root-ca.pem 파일을 root-ca.crt 변경 후 더블 클릭 후 인증서 설치
2. 현재 사용자
3. 모든 인증서를 다음 저장소에 저장 > 찾아보기 > 신뢰할 수 있는 루트 인증 기관
4. 마침
```

## 백그라운드 앱 끄기
```
개인 정보 설정 -> 백그라운드 앱
```
<!--
## 최고의 성능
```cmd
powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
```
-->

## tracert
```cmd
tracert naver.com
```

## .cmd 파일
```cmd
@echo off
rem 'rem은 주석'
rem sc query wiredService
rem sc query "CCDN Service"
sc query NATService
set /p confirmStr=Do you want to delete "NATService" service?(y/n)
if /i "%confirmStr%" == "y" goto YES
if /i not "%confirmStr%" == "y" goto NO

:YES
echo "NATService" is deleting
sc stop NATService
sc delete NATService

:NO
echo.

pause

rem "윈도우 업데이트 서비스 확인"
sc query wuauserv
```

<!--
## DirectX (최종)
* https://www.microsoft.com/ko-kr/download/confirmation.aspx?id=35
-->

## NVM cmd 설치
```cmd
@echo off
chcp 65001 > nul

@rem !errorlevel! 사용
setlocal EnableDelayedExpansion

set BASE_DIR=%~dp0
@rem 사용자 변수 Path만 %USER_PATH%에 넣기
for /f "tokens=2,*" %%a in ('reg query HKCU\Environment /v Path') do set USER_PATH=%%b
set NVM_HOME=%BASE_DIR%nvm
set NVM_SYMLINK=%BASE_DIR%nvm4w

echo Install NVM-1.2.2+Node-22.23.2
echo 1. Install
echo 2. Uninstall

choice /c 12 /n /m "Choose (1-2): "

if errorlevel 2 (
    @rem 사용자 변수에 %NVM_HOME%나 %NVM_SYMLINK% 있으면 %NVM_HOME%, %NVM_SYMLINK% 삭제
    echo ;%USER_PATH%; | findstr /i /c:";%NVM_HOME%;" /c:";%NVM_SYMLINK%;" >nul
    if !errorlevel! == 0 (
        nvm off

        reg delete HKCU\Environment /v NVM_HOME /f
        reg delete HKCU\Environment /v NVM_SYMLINK /f

        set NEW_USER_PATH=
        for %%a in ("%USER_PATH:;=" "%") do (
          if not %%~a == %%NVM_HOME%% if not %%~a == %%NVM_SYMLINK%% if not "%%~a" == "" (
            set "NEW_USER_PATH=!NEW_USER_PATH!%%~a;"
          )
        )
        setx PATH "!NEW_USER_PATH!"
    )

    echo Uninstall Completed
    pause
    exit /b 0
)

@rem 사용자 변수에 %NVM_HOME% 없으면 %NVM_HOME%, %NVM_SYMLINK% 추가
echo ;%USER_PATH%; | find /i ";%NVM_HOME%;" >nul
if !errorlevel! == 1 (
    setx NVM_HOME %NVM_HOME%
    setx NVM_SYMLINK %NVM_SYMLINK%
    setx PATH "%USER_PATH%%%NVM_HOME%%;%%NVM_SYMLINK%%;"
    set PATH=%USER_PATH%%NVM_HOME%;%NVM_SYMLINK%;

    @rem NVM 설정
    del /q %NVM_HOME%\settings.txt
    echo root: %NVM_HOME%> %NVM_HOME%\settings.txt
    echo path: %NVM_SYMLINK%>> %NVM_HOME%\settings.txt
)

call nvm ls
@echo on

call nvm use 22
@echo on

call node -v
@echo on

call npm -v
@echo on

@echo Install Completed
pause
```

## Services
```cmd
rem cmd 관라자 권한으로 실행

rem 서비스 등록
sc create "서비스 이름" start= demand displayname= "서비스 이름" binpath= "C:\서비스.bat"
rem = 뒤에 스페이스 한칸 띄어야 한다.

rem 서비스 상태
sc query "서비스 이름"

rem 서비스 시작
sc start "서비스 이름"
rem StartService FAILED 1053: The service did not respond to the start or control request in a timely fashion.
rem regedit > HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control > DWORD32 > ServicesPipeTimeout: 180000
rem 재시작 후에 또 "StartService FAILED 1053" 발생하면 NSSM를 설치한다.

rem 서비스 종료
sc stop "서비스 이름"

rem 삭제
sc create "서비스 이름"
```
* [StartService FAILED 1053](https://www.partitionwizard.com/clone-disk/windows-could-not-start-the-service-on-local-computer-error-1053.html)

### NSSM
* https://nssm.cc
* https://stackoverflow.com/questions/415409/run-batch-file-as-a-windows-service
* https://github.com/ovdncids/tools/blob/master/download/nssm-2.24.zip
```cmd
nssm-2.24\wind64\nssm.exe install "서비스 이름"
rem nssm GUI가 실행되고, 실행 파일 및 아큐먼트를 설정 할 수 있다.

nssm start "서비스 이름"
rem nssm 시작하면 윈도우 Service 또한 시작된다.
rem regedit > HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services > "서비스 이름"이 추가 된다.
```

## 출력 결과를 Log 파일에 넣고 완료 후 Log 파일 출력
```cmd
@rem > 하나는 파일 처음부터 다시 쓰기, >> 2개는 파일 이어서 쓰기
call npm install > npm_install.log 2>&1 & type npm_install.log
```

## 윈도우에서 Mac북을 보조 모니터로 사용하기
* [Server Windows](https://www.spacedesk.net)
* [Client](http://viewer.spacedesk.net)

# WSL (Windows Subsystem for Linux)
* https://learn.microsoft.com/ko-kr/windows/wsl/install
* https://www.yalco.kr/_01_install_wsl
```sh
# PowerShell 관리자 권한으로 실행

# wsl2 버전 기본 설치
wsl --install
# 설치 가능한 Linux 버전 보기
wsl -l -o
# Ubuntu 설치
wsl --install -d Ubuntu
# Ubuntu 실행
Ubuntu
# 설치된 WSL 목록
wsl -l -v
# 실행중인 모든 WSL 종료
wsl --shutdown
# Ubuntu 등록 삭제
wsl --unregister Ubuntu
```
* [0x80370102 오류](https://velog.io/@jaylnne/WSL-Error-0x80370102-%ED%95%B4%EA%B2%B0)

## Ubuntu
* [Docker - Ubuntu](https://github.com/ovdncids/tools/blob/master/Docker.md#shell-%EC%A0%91%EC%86%8D)
* [Raspberry Pi - MariaDB](https://github.com/ovdncids/raspberrypi-curriculum#mariadb)

## Windows 11 앱 최신버전으로 올리기
```cmd
winget upgrade --all
```

## 윈도우11이 블루스키린 떴을때 오류 찾기
```cmd
Win + x > 이벤트 뷰어 > Windows 로그 > 시스템 > 오류 > C:\WINDOWS\Minidump\070426-17343-01.dmp 비슷한 문구 확인 > D:\에 복사 (바로 열 수 없음)
Microsoft Store > WinDbg 설치 > Open dump file > D:\070426-17343-01.dmp > `2: kd>` 입력창 > !analyze -v > 내용을 ChatGPT에 물어보기
```

## NVIDIA 드라이버 깔끔 삭제 - DDU
* https://www.wagnardsoft.com
* 새로운 NVIDIA 드라이버 다운로드 > DDU 설치 > 인터넷 끄기 >  DDU 실행 및 NVIDIA 드라이버 삭제 > 재부팅 > 새로운 NVIDIA 드라이버 설치 > 재부팅 > 인터넷 켜기

## 다음팟 플레이어 그림 파일 재생
* 환경 설정 > 파일 연결 > 파일 열기에 표시되는 확장자 설정... > 비디오 > `png jpg jpeg gif` 
