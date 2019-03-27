#include <bits/stdc++.h>

using namespace std;

// Complete the hourglassSum function below.
int hourglassSum(int arr[][6]) {
    int sum=0;
    int max=0;
    int first_row=0;
    int middle=0;
    int last_row=0;
    int column=0;
    int f=4;
    int row=0;
    int pehlibaar=0;
    while (f>0)
    {
        for(int i=0;i<4;i++)
        {
            sum=0;
            first_row=0;
            last_row=0;
            middle=0;
            for(int j=i;j<i+3;j++)
            {
                first_row=first_row+arr[row][j];
            }
        middle=arr[row+1][i+1];
            for(int j=i;j<i+3;j++)
            {
                last_row=last_row+arr[row+2][j];
            }
            sum=sum+first_row+last_row+middle;
            cout<<sum<<" ** "<<max<<endl;
            if(sum>max || pehlibaar==0)
            {
                cout<<"##Inside"<<endl;
                max=sum;
                pehlibaar=1;
            }
        
        }
        row++;      


        f--;

    }

    cout<<max;

    return max;


}

int main()
{
    ofstream fout(getenv("OUTPUT_PATH"));

    int arr[6][6];
    for (int i = 0; i < 6; i++) {
        

        for (int j = 0; j < 6; j++) {
            cin >> arr[i][j];
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }

    int result = hourglassSum(arr);

    fout << result << "\n";

    fout.close();

    return 0;
}

