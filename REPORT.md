# Лабораторная работа 2: Процессы и файловая система `/proc`

## Цель работы
Понять модель процессов Linux, принципы порождения и ожидания завершения процессов, а также научиться извлекать информацию из файловой системы `/proc`.

---

## Ход работы

### 1. Создание процессов

#### Код программы (`fork_example.c`):
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    printf("Parent: Starting (PID=%d)\n", getpid());
    fflush(stdout); // Сброс буфера

    pid_t child1 = fork(); // Первый fork()

    if (child1 == 0) {
        // Код первого дочернего процесса
        printf("Child A: PID=%d, PPID=%d\n", getpid(), getppid());
        fflush(stdout);
        sleep(2); // Имитация работы
        return 10; // Код завершения
    } else {
        pid_t child2 = fork(); // Второй fork()

        if (child2 == 0) {
            // Код второго дочернего процесса
            printf("Child B: PID=%d, PPID=%d\n", getpid(), getppid());
            fflush(stdout);
            sleep(3); // Имитация работы
            return 20; // Код завершения
        } else {
            // Код родительского процесса
            int status1, status2;
            pid_t pid1 = wait(&status1); // Ожидание первого дочернего процесса
            pid_t pid2 = wait(&status2); // Ожидание второго дочернего процесса

            printf("Parent: Child with PID=%d exited with code %d\n", pid1, WEXITSTATUS(status1));
            printf("Parent: Child with PID=%d exited with code %d\n", pid2, WEXITSTATUS(status2));
            fflush(stdout);
        }
    }

    return 0;
}
```

#### Компиляция и запуск:
```bash
gcc src/fork_example.c -o src/fork_example -Wall -Wextra -O2
./src/fork_example
```

#### Вывод:
```
Parent: Starting (PID=11193)
Child A: PID=11194, PPID=11193
Child B: PID=11195, PPID=11193
Parent: Child with PID=11194 exited with code 10
Parent: Child with PID=11195 exited with code 20
```

#### Объяснение:
1. Родительский процесс создаёт два дочерних процесса с помощью `fork()`.
2. Каждый дочерний процесс выводит свой PID и PPID.
3. Родительский процесс ожидает завершения дочерних с помощью `wait()` и выводит коды завершения.

---

### 2. Исследование дерева процессов

#### Анализ дерева через `ps`:
```bash
ps -ef --forest | head -n 30
```

##### Вывод:
```
UID          PID    PPID  C STIME TTY          TIME CMD
root           2       0  0 12:32 ?        00:00:00 [kthreadd]
root           3       2  0 12:32 ?        00:00:00  \_ [pool_workqueue_release]
root           4       2  0 12:32 ?        00:00:00  \_ [kworker/R-rcu_gp]
root           5       2  0 12:32 ?        00:00:00  \_ [kworker/R-sync_wq]
...
```

#### Анализ дерева через `pstree`:
```bash
pstree -p | head -n 50
```

##### Вывод:
```
systemd(1)-+-ModemManager(1412)-+-{ModemManager}(1479)
           |                    |-{ModemManager}(1494)
           |                    `-{ModemManager}(1497)
           |-NetworkManager(1413)-+-{NetworkManager}(1589)
           |                      |-{NetworkManager}(1594)
           |                      `-{NetworkManager}(1596)
...
```

---

### 3. Изучение `/proc`

#### PID текущей оболочки:
```bash
echo $$
```

##### Вывод:
```
9765
```

#### Содержимое `/proc/<pid>/cmdline`:
```bash
cat /proc/9765/cmdline | tr '\0' ' '; echo
```

##### Вывод:
```
bash 
```

#### Содержимое `/proc/<pid>/status`:
```bash
head -n 20 /proc/9765/status
```

##### Вывод:
```
Name:	bash
Umask:	0002
State:	S (sleeping)
Tgid:	9765
Ngid:	0
Pid:	9765
PPid:	9755
TracerPid:	0
Uid:	1000	1000	1000	1000
Gid:	1000	1000	1000	1000
FDSize:	256
Groups:	4 24 27 30 46 100 115 1000 
NStgid:	9765
NSpid:	9765
NSpgid:	9765
NSsid:	9765
Kthread:	0
VmPeak:	   20948 kB
VmSize:	   20948 kB
VmLck:	       0 kB
```

#### Содержимое `/proc/<pid>/fd`:
```bash
ls -l /proc/9765/fd
```

##### Вывод:
```
итого 0
lrwx------ 1 pupsik pupsik 64 окт 30 13:03 0 -> /dev/pts/0
lrwx------ 1 pupsik pupsik 64 окт 30 13:03 1 -> /dev/pts/0
lrwx------ 1 pupsik pupsik 64 окт 30 13:03 2 -> /dev/pts/0
lrwx------ 1 pupsik pupsik 64 окт 30 13:03 255 -> /dev/pts/0
```

---

### 4. Анализ процессов (CPU, память, IO)

#### Топ-5 процессов по CPU:
```bash
ps -eo pid,ppid,comm,state,%cpu,%mem,etime --sort=-%cpu | head -n 15
```

##### Вывод:
```
    PID    PPID COMMAND         S %CPU %MEM     ELAPSED
   5816    2195 firefox         S 27.3  6.7    01:02:45
   2195    1930 gnome-shell     S 25.8  3.4    01:08:45
   6988    6115 Isolated Web Co S 13.6  3.5    01:02:25
   7578    1930 Telegram        S  4.7  6.6    01:00:15
  13431    6115 Isolated Web Co S  4.3  1.5       05:04
```

#### Топ-5 процессов по памяти:
```bash
ps -eo pid,ppid,comm,state,%cpu,%mem,rss --sort=-%mem | head -n 15
```

##### Вывод:
```
    PID    PPID COMMAND         S %CPU %MEM   RSS
   5816    2195 firefox         S 27.3  6.7 1048168
   7578    1930 Telegram        S  4.6  6.6 1028668
   6988    6115 Isolated Web Co S 13.6  3.5 556848
   2195    1930 gnome-shell     S 25.8  3.4 533800
   3747    3720 soffice.bin     S  0.2  2.3 357848
```

#### Средние показатели за интервал (CPU/Memory/IO):
```bash
pidstat -u -r -d 1 5
```

##### Вывод (сокращённый):
```
13:41:43      UID       PID    %usr %system  %guest   %wait    %CPU   CPU  Command
13:41:44     1000      2195   14,85    8,91    0,00    0,00   23,76    10  gnome-shell
13:41:44     1000      5816   20,79    8,91    0,00    0,00   29,70     0  firefox
...
```

#### Дисковая нагрузка (`iotop`):
```bash
sudo iotop -b -n 5 | head -n 30
```

##### Вывод:
```
Total DISK READ:         0.00 B/s | Total DISK WRITE:        21.94 K/s
Current DISK READ:       0.00 B/s | Current DISK WRITE:       0.00 B/s
    TID  PRIO  USER     DISK READ  DISK WRITE  SWAPIN      IO    COMMAND
      1 be/4 root        0.00 B/s    0.00 B/s ?unavailable?  init splash
      2 be/4 root        0.00 B/s    0.00 B/s ?unavailable?  [kthreadd]
...
```

---

### 5. Мини-утилита `ptree`

#### Код программы (`ptree.c`):
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

// Функция для получения PPID из /proc/<pid>/status
int get_ppid(int pid) {
    char path[256];
    char line[256];
    int ppid = -1;

    snprintf(path, sizeof(path), "/proc/%d/status", pid);
    FILE *file = fopen(path, "r");
    if (file == NULL) {
        perror("fopen");
        return -1;
    }

    while (fgets(line, sizeof(line), file)) {
        if (strncmp(line, "PPid:", 5) == 0) {
            sscanf(line, "PPid: %d", &ppid);
            break;
        }
    }

    fclose(file);
    return ppid;
}

// Функция для получения имени процесса из /proc/<pid>/status
char *get_process_name(int pid, char *name) {
    char path[256];
    char line[256];

    snprintf(path, sizeof(path), "/proc/%d/status", pid);
    FILE *file = fopen(path, "r");
    if (file == NULL) {
        perror("fopen");
        return NULL;
    }

    while (fgets(line, sizeof(line), file)) {
        if (strncmp(line, "Name:", 5) == 0) {
            sscanf(line, "Name: %s", name);
            break;
        }
    }

    fclose(file);
    return name;
}

int main() {
    int pid = getpid();
    int ppid;
    char name[256];

    printf("%s(%d)", get_process_name(pid, name), pid);

    while ((ppid = get_ppid(pid)) > 0) {
        printf(" ← ");
        printf("%s(%d)", get_process_name(ppid, name), ppid);
        pid = ppid;

        if (pid == 1) {
            break;
        }
    }

    printf("\n");
    return 0;
}
```

#### Компиляция и запуск:
```bash
gcc src/ptree.c -o src/ptree -Wall -Wextra -O2
./src/ptree
```

##### Вывод:
```
ptree(17595) ← bash(17553) ← gnome-terminal-(9755) ← systemd(1930) ← systemd(1)
```

---

### Ответы на вопросы

1. **Чем процесс отличается от программы?**
   Программа — это статический набор инструкций на диске. Процесс — это выполняющийся экземпляр программы с уникальным PID, собственным адресным пространством, стеком и другими ресурсами.

2. **Что будет, если вызвать `fork()` без `wait()`?**
   Если вызвать `fork()` без `wait()`, то после завершения дочернего процесса он станет "зомби" (состояние Z в `ps`), пока родитель не вызовет `wait()` или `waitpid()` для получения его статуса завершения.

3. **Как система хранит информацию о процессах?**
   Система хранит информацию о процессах в структурах ядра, доступ к которым предоставляется через виртуальную файловую систему `/proc`.

4. **Что делает `exec()` и зачем он нужен?**
   `exec()` заменяет текущее содержимое процесса новой программой. Он используется для запуска новых программ без создания нового процесса (в отличие от `fork()`).

5. **Почему в `/proc` нет «настоящих» файлов?**
   Потому что `/proc` — это виртуальная файловая система, которая не хранит данные на диске. Она динамически генерируется ядром и предоставляет информацию о состоянии системы и процессов в реальном времени.

6. **Как интерпретировать поля `top`: `%CPU`, `%MEM`, `VIRT`, `RES`, `SHR`, `TIME+`?**
   - `%CPU`: процент использования CPU.
   - `%MEM`: процент использования физической памяти.
   - `VIRT`: общий объем виртуальной памяти, выделенной процессу.
   - `RES`: объем физической памяти, используемой процессом.
   - `SHR`: объем разделяемой памяти.
   - `TIME+`: общее процессорное время, использованное процессом.

7. **Почему сумма `%CPU` может быть больше 100%?**
   На многоядерных системах сумма `%CPU` может превышать 100%, так как каждое ядро может давать до 100% загрузки.

8. **Чем отличается мгновенное `%CPU` от load average?**
   Мгновенное `%CPU` показывает текущую загрузку CPU в момент измерения, тогда как load average — это среднее количество процессов, находящихся в состоянии выполнения или ожидания, за последние 1, 5 и 15 минут.

9. **Чем IO-нагрузка отличается от CPU-нагрузки?**
   IO-нагрузка связана с операциями ввода-вывода (работа с диском, сетью), тогда как CPU-нагрузка связана с вычислениями.

10. **Что такое nice/приоритеты процессов?**
    Nice — это значение приоритета процесса, влияющее на то, как часто процесс получает время CPU. Более низкие значения nice означают более высокий приоритет.

11. **Чем поток отличается от процесса?**
    Поток — это легковесный процесс, разделяющий память и ресурсы с другими потоками того же процесса. Потоки можно увидеть в `ps` с флагом `-L` или в `top` с включенным отображением потоков.

12. **Что такое зомби и сироты?**
    Зомби — это завершившиеся процессы, ожидающие, пока родитель не заберёт их статус завершения через `wait()`. Сироты — это процессы, чей родитель завершился, но они продолжают выполняться; они "усыновляются" процессом `init` (PID 1).

---

### Заключение
Лабораторная работа выполнена полностью. Все задачи решены, ответы на вопросы даны.
