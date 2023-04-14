The core code of the project could largely be considered the bytes to images conversion algorithm.
<br>

First, the bytes are rendered from an input file (which the user wishes to store in the storage). Second, it is necessary to encrypt those bytes to insure security in our storage service. Third, we need to represent the (encrypted) bytes as pixel data, currently, we are using 8 pixels for each byte, where a black or white pixel is representative of 0 or 1, respectively. Lastly, we need to parse the generated binary matrix to BufferedImages so it can later be converted into a video.
<br>

`  @Override
    public Pair<List<BufferedImage>, String> convertFileToImageList(MultipartFile file, String password, String name) {

        log.info("\t \t Getting bytes from file and encrypting them..");
        byte[] fileContent = ByteArrayUtil.readMultipartFileToByteArray(file);

        try {
            fileContent = FileEncryptionUtil.encryptFile(fileContent, password);
        } catch (GeneralSecurityException e) {
            throw new FileEncryptionException(StatusCode.FILE_ENCRYPTION_ERROR,e.getMessage());
        }


        log.info("\t \t Converting encrypted bytes to binary string..");
        String binaryString = ByteArrayUtil.toBinaryString(fileContent);
        int totalPixels = binaryString.length();
        String videoName = name + "-" + totalPixels;

        log.info("\t \t Converting binary string to buffered images..");

        // Adjusting images
        int[] imageData = ImageUtil.calculateMultiplication(totalPixels, ImageConstants.TARGET_WIDTH, ImageConstants.TARGET_HEIGHT);
        String conversionBinaryString = ImageUtil.addRandomize(binaryString, imageData[1]);
        imageData = ImageUtil.calculateMultiplication(conversionBinaryString.length(), ImageConstants.TARGET_WIDTH, ImageConstants.TARGET_HEIGHT);

        // Split the binary string into smaller chunks
        List<String> binaryChunks = new ArrayList<>();
        for (int i = 0; i < imageData[0]; i++) {
            int startIndex = i * ImageConstants.PIXELS_PER_IMAGE;
            int endIndex = startIndex + ImageConstants.PIXELS_PER_IMAGE;
            String chunk = conversionBinaryString.substring(startIndex, endIndex);
            binaryChunks.add(chunk);
        }

        // Create Buffered images
        List<BufferedImage> imageList = new ArrayList<>();
        for (int i = 0; i < binaryChunks.size(); i++) {
            imageList.add(BinaryUtil.createImage(binaryChunks.get(i), ImageConstants.TARGET_WIDTH, ImageConstants.TARGET_HEIGHT));
        }

        return new Pair<>(imageList, videoName);
    }`