StableDiffusiion 로컬에 설치하기

1. Anaconda 설치 -> Automatic111 설치를 위해서는 Python이 3.10.6이어야 함(현재기준(2024.06.19))
https://repo.anaconda.com/archive/ 들어간 후 2022.10버전 다운로드
2. Anaconda Prompt : (base) ~~ > conda create -n diffusion python=3.10.6
3. Anaconda Prompt : (base) ~~ > activate diffusion
4. Anaconda Prompt : (diffusion) ~~ > conda install git
5. Anaconda Prompt : (diffusion) ~~ > git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
6. ~~ 해당하는 폴더에 들어가 stable diffusion 파일의 webui-user.bat -> 편집 
  -> [메모장] set COMMANDLINE_ARGS = --xformers -> 저장
7. AnacondaPrompt로 다시 들어가서 
   : (diffusion) ~~ > cd stabe-diffusion-webui
8. Anaconda Prompt : (diffusion) ~~ stabe-diffusion-webui>webui-user.bat

한글 경로일 경우 에러가 날 수 있으므로 옮기기

나타났던 에러:
stderr: ERROR: Exception: Traceback (most recent call last): File "C:\Users\\stable-diffusion-webui\venv\lib\site-packages\pip\_internal\cli\base_command.py", line 167, in exc_logging_wrapper status = run_func(*args) File "C:\Users\\stable-diffusion-webui\venv\lib\site-packages\pip\_internal\cli\req_command.py", line 247, in wrapper return func(self, options, args) File "C:\Users\\stable-diffusion-webui\venv\lib\site-packages\pip\_internal\commands\install.py", line 461, in run installed = install_given_reqs( File "C:\Users\\stable-diffusion-webui\venv\lib\site-packages\pip\_internal\req\__init__.py", line 73, in install_given_reqs requirement.install( File "C:\Users\\stable-diffusion-webui\venv\lib\site-packages\pip\_internal\req\req_install.py", line 814, in install success = install_legacy( File "C:\Users\\stable-diffusion-webui\venv\lib\site-packages\pip\_internal\operations\install\legacy.py", line 117, in install record_lines = f.read().splitlines() UnicodeDecodeError: 'cp949' codec can't decode byte 0xec in position 9: illegal multibyte sequence

-> 파일 전체를 C드라이브 아래로 바꾸고 AnacondaPrompt에서 cd..로 올라가서 다시 진행