Welcome to the FunStorageRoom wiki!

# Unity YAML Usage Guide

## Overview

Unity는 YAML 파일을 사용한다. (Yet Another Markup Language) scene files, prefab files, 그리고 기타 types of assets.
형상 관리 시에 UnityYAML 을 사용하면 유니티 병합 시 일반적으로 나오는 Conflict 들을 자동으로 머지할 수 있다.

## 사용법
다음 경로의 유니티 공식 문서를 참고할것.  
https://docs.unity3d.com/kr/530/Manual/SmartMerge.html

```
[merge]
        tool = unityyamlmerge

        [mergetool "unityyamlmerge"]
        trustExitCode = false
        cmd = '<path to UnityYAMLMerge>' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"```
위 코드를 local의 .git/config 에 추가해준다.  
그러고 merge 후 conflict 발생 시, CLI에서 다음 명령어를 사용하면 된다.
```
git mergetool
```
UnityYAML이 처리하지 못하는 부분이 반드시 생기게 되는데 (eg. 단순한 text 변경 등..)  
이걸 Meld 를 이용하여 해결해 준다.