import java.awt.Cursor;
import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JTextField;
import javax.swing.JButton;
import javax.swing.SwingConstants;
import java.awt.Font;
import java.awt.event.ActionListener;
import java.util.Stack;
import java.awt.event.ActionEvent;

public class Test {

	private JFrame frmCalculator;
	private JTextField textField;

	/**
	 * Launch the application.
	 */
	public static void main(String[] args) {
		EventQueue.invokeLater(new Runnable() {
			public void run() {
				try {
					Test window = new Test();
					window.frmCalculator.setVisible(true);
				} catch (Exception e) {
					e.printStackTrace();
				}
			}
		});
	}

	/**
	 * Create the application.
	 */
	public Test() {
		initialize();
	}

	/**
	 * Initialize the contents of the frame.
	 */
	private void initialize() {
		frmCalculator = new JFrame();
		frmCalculator.setTitle("Calculator");
		frmCalculator.setBounds(100, 100, 401, 267);
		frmCalculator.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		frmCalculator.getContentPane().setLayout(null);
		
		textField = new JTextField();
		textField.setFont(new Font("Tahoma", Font.PLAIN, 18));
		textField.setHorizontalAlignment(SwingConstants.RIGHT);
		textField.setBounds(10, 11, 366, 33);
		frmCalculator.getContentPane().add(textField);
		textField.setColumns(10);
		
		JButton btnNewButton = new JButton("7");
		btnNewButton.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"7");
			}
		});
		btnNewButton.setBounds(10, 55, 55, 39);
		frmCalculator.getContentPane().add(btnNewButton);
		
		JButton button = new JButton("4");
		button.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"4");
			}
		});
		button.setBounds(10, 97, 55, 39);
		frmCalculator.getContentPane().add(button);
		
		JButton button_1 = new JButton("8");
		button_1.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"8");
			}
		});
		button_1.setBounds(69, 55, 55, 39);
		frmCalculator.getContentPane().add(button_1);
		
		JButton button_2 = new JButton("9");
		button_2.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"9");
			}
		});
		button_2.setBounds(129, 55, 55, 39);
		frmCalculator.getContentPane().add(button_2);
		
		JButton button_3 = new JButton("5");
		button_3.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"5");
			}
		});
		button_3.setBounds(69, 97, 55, 39);
		frmCalculator.getContentPane().add(button_3);
		
		JButton button_4 = new JButton("6");
		button_4.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"6");
			}
		});
		button_4.setBounds(129, 97, 55, 39);
		frmCalculator.getContentPane().add(button_4);
		
		JButton button_5 = new JButton("1");
		button_5.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent arg0) {
				textField.setText(textField.getText()+"1");
			}
		});
		button_5.setBounds(10, 140, 55, 39);
		frmCalculator.getContentPane().add(button_5);
		
		JButton button_6 = new JButton("2");
		button_6.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"2");
			}
		});
		button_6.setBounds(69, 140, 55, 39);
		frmCalculator.getContentPane().add(button_6);
		
		JButton button_7 = new JButton("3");
		button_7.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"3");
			}
		});
		button_7.setBounds(129, 140, 55, 39);
		frmCalculator.getContentPane().add(button_7);
		
		JButton button_8 = new JButton("+/-");
		button_8.setBounds(10, 183, 55, 39);
		frmCalculator.getContentPane().add(button_8);
		
		JButton button_9 = new JButton("0");
		button_9.setBounds(69, 183, 55, 39);
		frmCalculator.getContentPane().add(button_9);
		
		JButton button_10 = new JButton(",");
		button_10.setBounds(129, 183, 55, 39);
		frmCalculator.getContentPane().add(button_10);
		
		JButton btnC = new JButton("C");
		btnC.setBounds(202, 97, 55, 39);
		frmCalculator.getContentPane().add(btnC);
		
		JButton btnCe = new JButton("CE");
		btnCe.setBounds(262, 97, 55, 39);
		frmCalculator.getContentPane().add(btnCe);
		
		JButton btnBackspace = new JButton("Backspace");
		btnBackspace.setBounds(202, 55, 115, 39);
		frmCalculator.getContentPane().add(btnBackspace);
		
		JButton button_12 = new JButton("+");
		button_12.setBounds(202, 140, 55, 39);
		frmCalculator.getContentPane().add(button_12);
		
		JButton button_13 = new JButton("-");
		button_13.setBounds(262, 140, 55, 39);
		frmCalculator.getContentPane().add(button_13);
		
		JButton button_14 = new JButton("*");
		button_14.setBounds(202, 183, 55, 39);
		frmCalculator.getContentPane().add(button_14);
		
		JButton button_15 = new JButton("/");
		button_15.setBounds(262, 183, 55, 39);
		frmCalculator.getContentPane().add(button_15);
		
		JButton button_16 = new JButton("(");
		button_16.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+"(");
			}
		});
		button_16.setBounds(321, 55, 55, 39);
		frmCalculator.getContentPane().add(button_16);
		
		JButton button_17 = new JButton(")");
		button_17.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				textField.setText(textField.getText()+")");
			}
		});
		button_17.setBounds(321, 97, 55, 39);
		frmCalculator.getContentPane().add(button_17);
		
		JButton button_18 = new JButton("=");
		button_18.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent arg0) {
				String s = textField.getText();
				String str[] = s.split("[+\\-\\/\\*]");
			}
		});
		button_18.setBounds(321, 140, 55, 82);
		frmCalculator.getContentPane().add(button_18);
	}

}

