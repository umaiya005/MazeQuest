
#include <windows.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define rows 11
#define cols 20
#define cell 40
#define INF 999999

char maze[rows][cols + 1];

int pr = 1, pc = 1;
int moves = 0;

int path[rows][cols];
int pathType = 0;

int cost[rows][cols];
int pathCost = 0;

void clearpath()
{
    int i, j;

    for (i = 0; i < rows; i++)
        for (j = 0; j < cols; j++)
            path[i][j] = 0;

    pathType = 0;
    pathCost = 0;
}

void initializeCost()
{
    int i, j;

    for (i = 0; i < rows; i++)
    {
        for (j = 0; j < cols; j++)
        {
            if (maze[i][j] == 'M')
                cost[i][j] = 5;
            else if (maze[i][j] == 'W')
                cost[i][j] = 10;
            else
                cost[i][j] = 1;
        }
    }
}

void generateMaze()
{
    int visited[rows][cols] = {0};

    int sr[rows * cols];
    int sc[rows * cols];

    int top = 0;

    int dr[4] = {-2, 2, 0, 0};
    int dc[4] = {0, 0, -2, 2};

    int dirs[4];
    int i, j, k;
    int r, c, nr, nc;
    int temp, found;

    for (i = 0; i < rows; i++)
    {
        for (j = 0; j < cols; j++)
            maze[i][j] = '#';

        maze[i][cols] = '\0';
    }

    sr[top] = 1;
    sc[top] = 1;
    top++;

    visited[1][1] = 1;
    maze[1][1] = '.';

    while (top > 0)
    {
        r = sr[top - 1];
        c = sc[top - 1];

        dirs[0] = 0;
        dirs[1] = 1;
        dirs[2] = 2;
        dirs[3] = 3;

        for (i = 3; i > 0; i--)
        {
            j = rand() % (i + 1);

            temp = dirs[i];
            dirs[i] = dirs[j];
            dirs[j] = temp;
        }

        found = 0;

        for (k = 0; k < 4; k++)
        {
            i = dirs[k];

            nr = r + dr[i];
            nc = c + dc[i];

            if (nr > 0 && nr < rows - 1 &&
                nc > 0 && nc < cols - 1 &&
                !visited[nr][nc])
            {
                maze[r + dr[i] / 2][c + dc[i] / 2] = '.';
                maze[nr][nc] = '.';

                visited[nr][nc] = 1;

                sr[top] = nr;
                sc[top] = nc;
                top++;

                found = 1;
                break;
            }
        }

        if (!found)
            top--;
    }

    for (i = 1; i < rows - 1; i++)
    {
        for (j = 1; j < cols - 1; j++)
        {
            if (maze[i][j] == '#')
            {
                if (rand() % 100 < 18)
                {
                    if (maze[i - 1][j] != '#' &&
                        maze[i + 1][j] != '#')
                        maze[i][j] = '.';

                    else if (maze[i][j - 1] != '#' &&
                             maze[i][j + 1] != '#')
                        maze[i][j] = '.';
                }
            }
        }
    }


    maze[1][1] = 'S';
    maze[rows - 2][cols - 2] = 'G';

    for (i = 1; i < rows - 1; i++)
    {
        for (j = 1; j < cols - 1; j++)
        {
            if (maze[i][j] == '.' && rand() % 100 < 18)
            {
                if (rand() % 2 == 0)
                    maze[i][j] = 'M';
                else
                    maze[i][j] = 'W';
            }
        }
    }

    pr = 1;
    pc = 1;
    moves = 0;

    clearpath();
    initializeCost();
}

void restart()
{
    generateMaze();
}

void bfs()
{
    int visited[rows][cols] = {0};

    int parr[rows][cols];
    int parc[rows][cols];

    int qr[rows * cols];
    int qc[rows * cols];

    int front = 0, back = 0;

    int dr[4] = {-1, 1, 0, 0};
    int dc[4] = {0, 0, -1, 1};

    int d, r, c, nr, nc;

    clearpath();

    qr[back] = pr;
    qc[back] = pc;
    back++;

    visited[pr][pc] = 1;

    while (front < back)
    {
        r = qr[front];
        c = qc[front];
        front++;

        if (maze[r][c] == 'G')
        {
            while (!(r == pr && c == pc))
            {
                path[r][c] = 1;

                int tr = parr[r][c];
                int tc = parc[r][c];

                r = tr;
                c = tc;
            }

            pathType = 1;
            return;
        }

        for (d = 0; d < 4; d++)
        {
            nr = r + dr[d];
            nc = c + dc[d];

            if (nr >= 0 && nr < rows &&
                nc >= 0 && nc < cols &&
                maze[nr][nc] != '#' &&
                !visited[nr][nc])
            {
                visited[nr][nc] = 1;

                parr[nr][nc] = r;
                parc[nr][nc] = c;

                qr[back] = nr;
                qc[back] = nc;
                back++;
            }
        }
    }
}

void dijkstra()
{
    int dist[rows][cols];

    int visited[rows][cols] = {0};

    int parr[rows][cols];
    int parc[rows][cols];

    int dr[4] = {-1, 1, 0, 0};
    int dc[4] = {0, 0, -1, 1};

    int i, j, d;
    int r, c, nr, nc;
    int minDist;

    clearpath();
    initializeCost();

    for (i = 0; i < rows; i++)
        for (j = 0; j < cols; j++)
            dist[i][j] = INF;

    dist[pr][pc] = 0;

    while (1)
    {
        minDist = INF;
        r = -1;
        c = -1;

        for (i = 0; i < rows; i++)
        {
            for (j = 0; j < cols; j++)
            {
                if (!visited[i][j] &&
                    dist[i][j] < minDist)
                {
                    minDist = dist[i][j];
                    r = i;
                    c = j;
                }
            }
        }

        if (r == -1)
            break;

        if (maze[r][c] == 'G')
            break;

        visited[r][c] = 1;

        for (d = 0; d < 4; d++)
        {
            nr = r + dr[d];
            nc = c + dc[d];

            if (nr >= 0 && nr < rows &&
                nc >= 0 && nc < cols &&
                maze[nr][nc] != '#' &&
                !visited[nr][nc])
            {
                int newDist = dist[r][c] + cost[nr][nc];

                if (newDist < dist[nr][nc])
                {
                    dist[nr][nc] = newDist;

                    parr[nr][nc] = r;
                    parc[nr][nc] = c;
                }
            }
        }
    }

    r = rows - 2;
    c = cols - 2;

    if (dist[r][c] == INF)
        return;

    pathCost = dist[r][c];

    while (!(r == pr && c == pc))
    {
        path[r][c] = 1;

        int tr = parr[r][c];
        int tc = parc[r][c];

        r = tr;
        c = tc;
    }

    pathType = 2;
}

void dfs()
{
    int visited[rows][cols] = {0};

    int parr[rows][cols];
    int parc[rows][cols];

    int sr[rows * cols];
    int sc[rows * cols];

    int top = 0;

    int dr[4] = {-1, 1, 0, 0};
    int dc[4] = {0, 0, -1, 1};

    int d, r, c, nr, nc;

    clearpath();

    sr[top] = pr;
    sc[top] = pc;
    top++;

    visited[pr][pc] = 1;

    while (top > 0)
    {
        top--;

        r = sr[top];
        c = sc[top];

        if (maze[r][c] == 'G')
        {
            while (!(r == pr && c == pc))
            {
                path[r][c] = 1;

                int tr = parr[r][c];
                int tc = parc[r][c];

                r = tr;
                c = tc;
            }

            pathType = 3;
            return;
        }

        for (d = 0; d < 4; d++)
        {
            nr = r + dr[d];
            nc = c + dc[d];

            if (nr >= 0 && nr < rows &&
                nc >= 0 && nc < cols &&
                maze[nr][nc] != '#' &&
                !visited[nr][nc])
            {
                visited[nr][nc] = 1;

                parr[nr][nc] = r;
                parc[nr][nc] = c;

                sr[top] = nr;
                sc[top] = nc;
                top++;
            }
        }
    }
}

LRESULT CALLBACK mywindow(HWND hwnd, UINT msg,
                          WPARAM wp, LPARAM lp)
{
    if (msg == WM_PAINT)
    {
        PAINTSTRUCT ps;
        HDC hdc = BeginPaint(hwnd, &ps);

        int i, j;
        char text[150];

        HBRUSH wallBrush = CreateSolidBrush(RGB(30, 30, 30));
        HBRUSH bfsBrush = CreateSolidBrush(RGB(100, 200, 255));
        HBRUSH dijBrush = CreateSolidBrush(RGB(255, 210, 80));
        HBRUSH dfsBrush = CreateSolidBrush(RGB(150, 220, 150));
        HBRUSH mudBrush = CreateSolidBrush(RGB(160, 100, 50));
        HBRUSH waterBrush = CreateSolidBrush(RGB(80, 150, 220));
        HBRUSH whiteBrush = CreateSolidBrush(RGB(255, 255, 255));
        HBRUSH playerBrush = CreateSolidBrush(RGB(220, 50, 50));

        for (i = 0; i < rows; i++)
        {
            for (j = 0; j < cols; j++)
            {
                RECT rect;

                rect.left = j * cell;
                rect.top = i * cell;
                rect.right = (j + 1) * cell;
                rect.bottom = (i + 1) * cell;

                HBRUSH brush = whiteBrush;

                if (maze[i][j] == '#')
                    brush = wallBrush;

                else if (path[i][j] == 1)
                {
                    if (pathType == 1)
                        brush = bfsBrush;
                    else if (pathType == 2)
                        brush = dijBrush;
                    else if (pathType == 3)
                        brush = dfsBrush;
                }

                else if (maze[i][j] == 'M')
                    brush = mudBrush;

                else if (maze[i][j] == 'W')
                    brush = waterBrush;

                FillRect(hdc, &rect, brush);

                FrameRect(hdc, &rect,
                          (HBRUSH)GetStockObject(GRAY_BRUSH));

                if (maze[i][j] == 'S')
                    TextOut(hdc, j * cell + 14,
                            i * cell + 12, "S", 1);

                if (maze[i][j] == 'G')
                    TextOut(hdc, j * cell + 14,
                            i * cell + 12, "G", 1);

                if (maze[i][j] == 'M')
                    TextOut(hdc, j * cell + 14,
                            i * cell + 12, "M", 1);

                if (maze[i][j] == 'W')
                    TextOut(hdc, j * cell + 14,
                            i * cell + 12, "W", 1);
            }
        }

        SelectObject(hdc, playerBrush);

        Ellipse(hdc,
                pc * cell + 8,
                pr * cell + 8,
                (pc + 1) * cell - 8,
                (pr + 1) * cell - 8);

        sprintf(text, "Moves: %d", moves);

        TextOut(hdc, 10, 450, text, lstrlen(text));

        if (pathType == 2)
        {
            sprintf(text, "Dijkstra Total Cost: %d", pathCost);
            TextOut(hdc, 150, 450, text, lstrlen(text));
        }

        TextOut(hdc, 10, 475,
                "Arrow: Move | SPACE: BFS | D: Dijkstra",
                lstrlen("Arrow: Move | SPACE: BFS | D: Dijkstra"));

        TextOut(hdc, 10, 500,
                "F: DFS | R: New Random Maze",
                lstrlen("F: DFS | R: New Random Maze"));

        TextOut(hdc, 10, 525,
                "M = Mud (5) | W = Water (10)",
                lstrlen("M = Mud (5) | W = Water (10)"));

        EndPaint(hwnd, &ps);

        DeleteObject(wallBrush);
        DeleteObject(bfsBrush);
        DeleteObject(dijBrush);
        DeleteObject(dfsBrush);
        DeleteObject(mudBrush);
        DeleteObject(waterBrush);
        DeleteObject(whiteBrush);
        DeleteObject(playerBrush);

        return 0;
    }

    if (msg == WM_KEYDOWN)
    {
        int nr = pr;
        int nc = pc;

        if (wp == VK_SPACE)
            bfs();

        else if (wp == 'D')
            dijkstra();

        else if (wp == 'F')
            dfs();

        else if (wp == 'R')
            restart();

        else
        {
            if (wp == VK_UP) nr--;
            if (wp == VK_DOWN) nr++;
            if (wp == VK_LEFT) nc--;
            if (wp == VK_RIGHT) nc++;

            if (nr >= 0 && nr < rows &&
                nc >= 0 && nc < cols &&
                maze[nr][nc] != '#' &&
                (nr != pr || nc != pc))
            {
                pr = nr;
                pc = nc;
                moves++;
            }

            clearpath();

            if (maze[pr][pc] == 'G')
            {
                char message[100];

                sprintf(message,
                        "You reached the goal in %d moves!",
                        moves);

                MessageBox(hwnd, message,
                           "MazeQuest", MB_OK);

                restart();
            }
        }

        InvalidateRect(hwnd, NULL, TRUE);

        return 0;
    }

    if (msg == WM_DESTROY)
    {
        PostQuitMessage(0);
        return 0;
    }

    return DefWindowProc(hwnd, msg, wp, lp);
}


int WINAPI WinMain(HINSTANCE hInst,
                   HINSTANCE hPrev,
                   LPSTR cmd,
                   int show)
{
    WNDCLASS wc = {0};

    HWND hwnd;
    MSG msg;

    srand((unsigned int)(time(NULL) ^ GetTickCount()));

    generateMaze();

    wc.lpfnWndProc = mywindow;
    wc.hInstance = hInst;
    wc.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);
    wc.lpszClassName = "mazequest";

    RegisterClass(&wc);

    hwnd = CreateWindow(
        "mazequest",
        "MazeQuest - Random Maze Generator",
        WS_OVERLAPPEDWINDOW,
        100, 50, 510, 620,
        NULL, NULL, hInst, NULL
    );

    ShowWindow(hwnd, show);

    while (GetMessage(&msg, NULL, 0, 0))
    {
        TranslateMessage(&msg);
        DispatchMessage(&msg);
    }

    return 0;
}

