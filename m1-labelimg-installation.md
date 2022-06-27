Data labeling에 사용되는 오픈소스 [labelimg](https://github.com/tzutalin/labelImg)가 m1맥에서 기본 main branch로 macOS용 설치를 진행하면 

```
note: This error originates from a subprocess, and is likely not a problem with pip.
error: metadata-generation-failed

× Encountered error while generating package metadata.
╰─> See above for output.

note: This is an issue with the package mentioned above, not pip.
hint: See above for details.
```
위와 같은 오류가 발생합니다. m1에서 labelimg를 설치하는 과정이 까다로울 수 있으니 미리 문서화 해놓겠습니다.

## pyside6 branch로 변경
```
git checkout pyside6
```
을 통해 기본 main branch가 아닌 pyside6 branch로 변경합니다.

## 필요한 library 설치 및 make
```
pip3 install pyside6 lxml
make pyside6
```

## labelimg 실행
```
python3 labelImg.py
```
그리고 labelImg.py가 위치한 폴더로 들어가 labelImg.py를 실행하면됩니다
