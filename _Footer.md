public static void main(String[] args) throws IOException {

        InputStreamReader read = new InputStreamReader(new FileInputStream( new File("/Volumes/gongju/return-carservice.txt")), "UTF-8");//考虑到编码格式
        BufferedReader bufferedReader = new BufferedReader(read);
        String line = null;
        while ((line = bufferedReader.readLine()) != null) {
         findStringInFile("/Users/a58/Desktop/access-2022-10-12.log",line);
        }
    }

    public static void findStringInFile(String path,String url) throws IOException {
         File file = new File(path);
         InputStreamReader read = new InputStreamReader(new FileInputStream(file), "UTF-8");//考虑到编码格式
        FileWriter fw = null;

        //如果文件存在，则追加内容；如果文件不存在，则创建文件
        File f=new File("/Users/a58/Desktop/access-2022-10-10-return.txt");
        fw = new FileWriter(f, true);

        BufferedReader bufferedReader = new BufferedReader(read);
         String line = null;
         while ((line = bufferedReader.readLine()) != null) {
             if(line.contains(url)){
                 System.out.println(url);
                 fw.write(url+"\r\n");
                fw.flush();
                 break;
             }			//指定字符串判断处
         }

        bufferedReader.close();
        fw.close();
    }