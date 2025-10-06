import java.util.Scanner;
public class max {
    public static void main(String[] args){
        int arr[]={3,7,9,5,2};
        int max=arr[0];
        int min=arr[0];
        for(int i=0;i<arr.length;i++)
         if(arr[i]>max)
         {
             max=arr[i];
         }
        for(int i=0;i<arr.length;i++)
        if(arr[i]<min)
        {
            min=arr[i];
        }
        System.out.println("Maximum of array is : " + max);
        System.out.println("Minimum of array is :" + min);
    }
}
