# joint.dia

## Graph

### toJSON()
생성된 joint.dia.Graph 객체를 json으로 반환


# joint.ui

## PaperScroll

## Stencil
엘리먼트 팔레트 플러그인

### group
비슷한 속성의 엘리먼트를 모아

### configuration

|key|description|defualt|
|---|---|---|
|paper|joint.dia.Paper 또는 joint.ui.PaperScroller 객체|
|width|팔레트 width|
|height|팔레트 height|
|search|element 검색어 지정|
|groups|element 그룹 `{label, index, closed}`|
|groupsToggleButtons|그룹을 열고 닫을 수 있는 버튼|`false`|
|dropAnimation|


--------------------------

## Halo
joint panel에서 element tool

- 삭제 remove
- 복제 clone
- 연결 link
- 복제 및 연결 fork
- 연결해제 unlink
- 크기조절 resize
- 방향조절 rotate

### configuration

|key|description|defualt|
|---|---|---|
|cellView|paper, graph properties|
|type|tool 타입|'surrounding'|
|loopLinkPreferredSide| self loop 만들 때 방향|'top'|
|loopLinkWidth| self loop link width 픽셀단위|40|
|rotateAngleGrid|회전각도정도|15|
|boxContent|element의 xy좌표, width, height를 정보를 보여줄 box|
|clearAll|

---------------------------------------

# 스타일링

*joint.setTheme('{이름}');* 사용 시 각 html element에 **.joint-theme-\{이름\}**으로 class가 붙음