import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.io.*;
import java.util.*;

public class MiniTextEditorWithAutoCorrect extends JFrame {
    
    JTextArea textArea = new JTextArea();
    File currentFile;
    
   
    private Map<String, String> autoCorrectMap = new HashMap<>();
    
    
    private boolean textChanged = false;
    private Timer autoCorrectTimer;
    
    MiniTextEditorWithAutoCorrect() {
        setTitle("Текстовый редактор с автозаменой");
        setSize(600, 400);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        
        
        initAutoCorrectMap();
        
       
        JMenuBar menuBar = new JMenuBar();
        JMenu fileMenu = new JMenu("Файл");
        
        JMenuItem open = new JMenuItem("Открыть");
        JMenuItem save = new JMenuItem("Сохранить");
        JMenuItem exit = new JMenuItem("Выход");
        
        open.addActionListener(e -> openFile());
        save.addActionListener(e -> saveFile());
        exit.addActionListener(e -> System.exit(0));
        
        fileMenu.add(open);
        fileMenu.add(save);
        fileMenu.addSeparator();
        fileMenu.add(exit);
        
        menuBar.add(fileMenu);
        setJMenuBar(menuBar);
        
        
        textArea.setFont(new Font("Monospaced", Font.PLAIN, 14));
        JScrollPane scrollPane = new JScrollPane(textArea);
        add(scrollPane);
        
       
        setupAutoCorrectListeners();
        
        setVisible(true);
    }
    
    
    private void initAutoCorrectMap() {
        
        autoCorrectMap.put("првивет", "привет");
        autoCorrectMap.put("здраствуйте", "здравствуйте");
        autoCorrectMap.put("огромное", "огромное");
        autoCorrectMap.put("спосибо", "спасибо");
        autoCorrectMap.put("извеняюсь", "извиняюсь");
        autoCorrectMap.put("вообщем", "в общем");
        autoCorrectMap.put("девченка", "девчонка");
        autoCorrectMap.put("мальчик", "мальчик");
        autoCorrectMap.put("доровье", "здоровье");
        autoCorrectMap.put("человек", "человек");
        autoCorrectMap.put("компуктер", "компьютер");
        autoCorrectMap.put("програма", "программа");
        autoCorrectMap.put("ашибка", "ошибка");
        autoCorrectMap.put("пажалуйста", "пожалуйста");
        autoCorrectMap.put("щас", "сейчас");
    }
    
   
    private void setupAutoCorrectListeners() {
        
        textArea.addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                /
                if (e.getKeyCode() == KeyEvent.VK_SPACE || e.getKeyCode() == KeyEvent.VK_ENTER) {
                    startAutoCorrect();
                }
                textChanged = true;
            }
        });
        
        
        autoCorrectTimer = new Timer(3000, e -> {
            if (textChanged) {
                startAutoCorrect();
                textChanged = false;
            }
        });
        autoCorrectTimer.start();
        
        
        textArea.addFocusListener(new FocusAdapter() {
            @Override
            public void focusLost(FocusEvent e) {
                startAutoCorrect(); // Проверка при потере фокуса
            }
        });
    }
    
   
    private void startAutoCorrect() {
        new Thread(() -> {
            
            SwingUtilities.invokeLater(() -> {
                performAutoCorrect();
            });
        }).start();
    }
    
   
    private void performAutoCorrect() {
        String text = textArea.getText();
        String originalText = text;
        
        
        String[] words = text.split("\\s+");
        StringBuilder correctedText = new StringBuilder();
        
        for (String word : words) {
           
            String cleanWord = word.replaceAll("[^а-яА-Яa-zA-Z]", "");
            
            
            if (autoCorrectMap.containsKey(cleanWord.toLowerCase())) {
                String correctedWord = autoCorrectMap.get(cleanWord.toLowerCase());
                
                
                if (Character.isUpperCase(word.charAt(0))) {
                    correctedWord = correctedWord.substring(0, 1).toUpperCase() + 
                                   correctedWord.substring(1);
                }
                
                
                String punctuation = word.substring(cleanWord.length());
                correctedText.append(correctedWord).append(punctuation).append(" ");
            } else {
                correctedText.append(word).append(" ");
            }
        }
        
        
        if (!correctedText.toString().trim().equals(originalText.trim())) {
            textArea.setText(correctedText.toString().trim());
            showCorrectionNotification();
        }
    }
    
    
    private void showCorrectionNotification() {
        JOptionPane.showMessageDialog(this, 
            "Текст был автоматически скорректирован!",
            "Автозамена",
            JOptionPane.INFORMATION_MESSAGE);
    }
    
    void openFile() {
        JFileChooser fc = new JFileChooser();
        if (fc.showOpenDialog(this) == JFileChooser.APPROVE_OPTION) {
            try {
                BufferedReader br = new BufferedReader(new FileReader(fc.getSelectedFile()));
                textArea.read(br, null);
                br.close();
                currentFile = fc.getSelectedFile();
                setTitle(fc.getSelectedFile().getName());
            } catch (Exception e) {
                JOptionPane.showMessageDialog(this, "Ошибка открытия файла");
            }
        }
    }
    
    void saveFile() {
        if (currentFile == null) {
            JFileChooser fc = new JFileChooser();
            if (fc.showSaveDialog(this) == JFileChooser.APPROVE_OPTION) {
                currentFile = fc.getSelectedFile();
            } else {
                return;
            }
        }
        
        try {
            BufferedWriter bw = new BufferedWriter(new FileWriter(currentFile));
            textArea.write(bw);
            bw.close();
            JOptionPane.showMessageDialog(this, "Файл сохранен!");
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Ошибка сохранения файла");
        }
    }
    
    @Override
    public void dispose() {
        if (autoCorrectTimer != null) {
            autoCorrectTimer.stop();
        }
        super.dispose();
    }
    
    public static void main(String[] args) {
        new MiniTextEditorWithAutoCorrect();
    }
}
