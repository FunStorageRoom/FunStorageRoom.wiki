Welcome to the FunStorageRoom wiki!

# Unity YAML Usage Guide

## Overview

Unity는 YAML 파일을 사용한다. (Yet Another Markup Language) scene files, prefab files, 그리고 기타 types of assets.
형상 관리 시에 UnityYAML 을 사용하면 유니티 병합 시 일반적으로 나오는 Conflict 들을 자동으로 머지할 수 있다.

## Table of Contents

1.[사용법]

## 사용법
다음 경로의 유니티 공식 문서를 참고할것.
https://docs.unity3d.com/kr/530/Manual/SmartMerge.html

```
[merge]
        tool = unityyamlmerge

        [mergetool "unityyamlmerge"]
        trustExitCode = false
        cmd = '<path to UnityYAMLMerge>' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"```