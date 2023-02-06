# 자주 묻는 질문(FAQ)

---

# Module 01. ROS

### X11 문제 (xlaunch, xeyes)

**증상**

```sh
Error: Can't open display: localhost:0.0
```

**답변**

우선, 본 강의자료는 WSL1으로 제작되었으므로, 만약 WSL2를 쓰고 계신다면 문제가 발생할 수 있습니다.  WSL1으로 변경하신 후 다시 시도바랍니다. Linux 배포판이 WSL 1 또는 WSL 2로 설정되어 있는지 확인하려면 `wsl -l -v` 명령을 사용합니다. 최근 설치되는 WSL은 기본 버전이 2로 잡혀있을 것이지만, WSL1에서만 가능한 기능들이 있습니다. 다음 명령은 WSL2를 1으로 바꿔줍니다.
`wsl --set-version Ubuntu-18.04 1`

그리고, 컴퓨터마다 작동하는 xlaunch 버전이 다를 수 있어서 일관된 답변이 어렵습니다. 강의자료 내용대로 안 된다면 우선 [rise-lab-skku/installation-guide/VcXsrv.md](https://github.com/rise-lab-skku/installation-guide/blob/master/docs/VcXsrv.md)
에 적힌 내용을 따라 해보시되, xlaunch 버전도 기존 설치된 것을 지우고 위 링크에 첨부된 버전으로 재설치하시길 바랍니다.

WSL2로 유지하면서 문제를 해결하려면 다음 내용을 `~/.bashrc`에 추가하면 될 것으로 기대됩니다만 테스트되지 않았습니다.[(출처)](https://community.mrtrix.org/t/wsl-mrview-could-not-connect-to-any-x-display/4775/2)
```sh
export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0
export LIBGL_ALWAYS_INDIRECT=0
```


### setup.bash: No such file or directory

**증상**

`$ echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc`를 입력 후에 `$ source ~/. bashrc`를 입력하면
```sh
-bash: /opt/ros/melodic/setup.bash: No such file or directory
```
와 같은 에러가 나서 이후에 진행이 어렵습니다.

**해결**

원인은 ROS가 설치되지 않아서 발생하는 오류입니다. ROS가 설치되었다면 반드시 /opt/ros/melodic/setup.bash 파일이 존재하게 됩니다.
공식 홈페이지(http://wiki.ros.org/melodic/Installation/Ubuntu)에 설치과정이 자세하게 적혀있으니 이를 따라 설치 후에 다시 시도해보시기 바랍니다.

### rosdep: command not found

**증상**

`$ sudo rosdep init `을 하면 `rosdep: command not found` 에러 발생

**해결**

Rosdep 명령이 없는 것은 ROS가 제대로 설치되어 있지 않아 생기는 문제입니다.
공식 홈페이지(http://wiki.ros.org/melodic/Installation/Ubuntu)에 설치과정이 자세하게 적혀있으니 이를 따라 설치 후에 다시 시도해보시기 바랍니다.


# Module 02. 기구학1

### QXcbConnection: XCB error: 170 문제

**증상**

```sh
QStandardPaths: XDG_RUNTIME_DIR points to non-existing path '/some/directory/you/specify', please create it with 0700 permissions.
failed to get the current screen resources
[ INFO] [1672845756.368597400]: rviz version 1.13.29
[ INFO] [1672845756.368751000]: compiled against Qt version 5.9.5
[ INFO] [1672845756.368787500]: compiled against OGRE version 1.9.0 (Ghadamon)
[ INFO] [1672845756.411568200]: Forcing OpenGl version 0.
QXcbConnection: XCB error: 170 (Unknown), sequence: 170, resource id: 90, major code: 146 (Unknown), minor code: 20
Segmentation fault (core dumped)
```

**답변**

**첫번째 방안**. VcXsrv를 실행할 때 Native opengl 설정이 비활성화 되어 있는지 확인해주세요.
다만 이 방법으로 문제가 해결되지 않을 가능성이 높습니다. 첫번째 방안으로 해결되지 않는다면 두번째 방안을 확인해주세요.
![opengl](https://github.com/rise-lab-skku/installation-guide/raw/master/img/VcXsrv/VcXsrv7.PNG)

**두번째 방안**. 터미널에서
```sh
echo $LIBGL_ALWAYS_INDIRECT 
```
명령을 입력하셨을 때 숫자 1 로 표시된다면, 다음 명령을 통해 0 으로 바꾸신 후 rviz를 다시 실행시켜 보세요.
```sh
export LIBGL_ALWAYS_INDIRECT=0
```
만약, 위 명령으로 문제가 해결되셨다면, basrhc 마지막에 
```sh
export LIBGL_ALWAYS_INDIRECT=0
```
를 추가하시면 매번 위 내용을 반복해서 입력하지 않으셔도 반영이 됩니다.
(출처) https://answers.ros.org/question/292272/qxcb-connection-xcb-error-170/

또한 본 강의자료는 WSL1을 기준으로 제작되었으니 `wsl --set-version Ubuntu-18.04 1` 명령으로 WSL 버전을 2(기본)에서 1으로 낮춰주실 것을 권장합니다.


### roslaunch가 되지 않습니다.

**증상**

```sh
roslaunch display.launch
```
위와 같이 입력했을 때 launch가 실행되지 않음.

**해결**

우선 roslaunch를 하실 때 현재 경로와 상관없이 `roslaunch <패키지명> <launch파일명>` 순서로 사용하셔야 합니다. 현재 첨부해주신 화면에서는 <패키지명>이 생략된 체, `roslaunch <launch파일명>` 으로 사용하여 roslaunch 명령어가 <launch파일명>을 <패키지명>으로 착각하여 실행이 안 되고 있는 것으로 보입니다.

