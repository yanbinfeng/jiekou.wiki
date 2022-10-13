Welcome to the jiekou wiki!
// 用restful插件导出的接口，不是我想要的，用下面方式可以把所有的接口梳理出来
 public static void main(String[] args) {
        //加载文件
        File file = new File("/Volumes/gongju/successs.txt");
        BufferedReader br = null;
        BufferedWriter bw = null;
        try {
            br = new BufferedReader(new FileReader(file));
            bw = new BufferedWriter(new FileWriter(new File("/Volumes/gongju/successa.txt")));
            String text = null;
            while(true){
                if (!((text=br.readLine())!=null)) break;
                String[] split = text.split("\\(class");
                String[] split1 = split[0].split("]");
                bw.write(split1[1]);
                bw.newLine();
            }
            bw.flush();
        } catch (IOException e) {
            e.printStackTrace();
        }finally {
            try {
                br.close();
                bw.close();
            } catch (IOException e) {
                e.printStackTrace();
            }

        }

    }