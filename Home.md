Welcome to the FunStorageRoom wiki!

# Unity YAML Usage Guide

## Overview

Unity는 YAML 파일을 사용한다. (Yet Another Markup Language) scene files, prefab files, 그리고 기타 types of assets.  
형상 관리 시에 UnityYAML 을 사용하면 유니티 병합 시 일반적으로 나오는 Conflict 들을 자동으로 머지할 수 있다.

## 설정법  
다음 경로의 유니티 공식 문서를 참고할것.  
https://docs.unity3d.com/kr/530/Manual/SmartMerge.html

UnityYAML은 우리의 Unity 폴더 안에 이미 존재한다.  
해당 exe 파일의 경로를 잘 찾아서  
(eg. 내 경로 "C:\Program Files\Unity\Hub\Editor\2022.3.26f1\Editor\Data\Tools\UnityYAMLMerge.exe") 아래에 잘 넣어주면 된다.
```
[merge]  
  tool = unityyamlmerge

[mergetool "unityyamlmerge"]  
  trustExitCode = false
  cmd = '<path to UnityYAMLMerge>' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"
```
위 코드를 local의 (프로젝트 폴더) .git/config 에 추가해준다.  
그러고 

UnityYAML이 처리하지 못하는 부분이 반드시 생기게 되는데 (eg. 단순한 text 변경 등..)  
이걸 Meld 를 이용하여 해결해 준다. 설치를 해 주고 (경로는 기본값으로 하는것 추천)  
사용하는 UnityYAML 이 있는 폴더(Tool) 의 mergespecfile.txt 을 수정해준다. 사진처럼 수정해주면 된다.  

![image](https://github.com/FunStorageRoom/FunStorageRoom/assets/55565839/3b973362-f51b-4369-ada9-6da48c1a0732)

설정이 완료되면, UnityYAML이 해결하지 못하는 Conflict가 감지되면 설정한 경로의 Meld가 자동으로 실행된다.  
이제 그 Meld에서 Conflict를 손수 해결해 주면 된다.

## 사용법
merge 후 conflict 발생 시, CLI에서 다음 명령어를 사용하면 된다.

```
git mergetool
```
이거로 해결 안되면 자동으로 Meld 가 실행된다. 거기서 마저 수정해주면 된다.
완료되면 푸쉬해준다.

```
git add .
git commit
git push origin [우리는 Develop]
```
